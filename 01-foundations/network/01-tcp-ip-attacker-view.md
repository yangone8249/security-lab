# 01. TCP/IP를 공격자 눈으로 보기 + Wireshark 읽는 법

- 회차: 3회차 (2026-11-26)
- 단계: 1단계 기초 — 네트워크 보안 ①
- 진행 방식: 개념 먼저 (캡처 실습은 실습 PC 준비 후)

## 1. 계층별 공격 지점 [필수]
| 계층 | 주요 요소 | 공격자가 노리는 것 | 방어자가 보는 것 |
|---|---|---|---|
| L2 데이터링크 | MAC, ARP | ARP 스푸핑 (중간자 공격) | 같은 IP에 MAC이 바뀜 |
| L3 네트워크 | IP, ICMP | IP 스푸핑, ping 스윕 (살아있는 호스트 찾기) | 한 IP가 대역 전체에 ICMP 전송 |
| L4 전송 | TCP, UDP, 포트 | 포트 스캔, SYN flood | 짧은 시간에 여러 포트로 SYN |
| L7 응용 | HTTP, SMTP, DNS | 평문 탈취, 웹 공격, DNS 정찰 | 평문 프로토콜, 이상한 질의 |

## 2. TCP 3-way handshake와 포트 상태 [필수]
```
클라이언트 → SYN        → 서버
클라이언트 ← SYN/ACK    ← 서버
클라이언트 → ACK        → 서버   (연결 성립)
```
주요 플래그: SYN(연결 요청), ACK(확인), FIN(정상 종료), RST(강제 종료/거부), PSH(데이터 즉시 전달)

| 보낸 것 | 돌아온 것 | 스캐너 판정 | 의미 |
|---|---|---|---|
| SYN | SYN/ACK | open | 서비스가 떠 있음 |
| SYN | RST | closed | 호스트는 살아있지만 서비스 없음 |
| SYN | 응답 없음 | filtered | 방화벽이 drop |
| UDP | ICMP port unreachable | closed | |
| UDP | 응답 없음 | open\|filtered | UDP 스캔이 느리고 애매한 이유 |

- **drop vs reject**: reject는 RST나 ICMP로 "없다"고 답해 줌 → 공격자에게 정보를 줌. 외부 방향은 보통 drop
- **SYN 스캔(-sS)**: SYN/ACK를 받으면 ACK 대신 RST를 보내 연결을 끝까지 맺지 않음 (half-open) → 애플리케이션 로그에 안 남을 수 있음. 방화벽·IDS 로그로 잡아야 함
- **Connect 스캔(-sT)**: 연결을 완전히 맺음 → 서비스 로그에 남음
- **SYN flood**: half-open 연결로 서버 대기열을 가득 채움 → 가용성(A) 공격

## 3. Wireshark 읽는 법 [필수]
### 화면 3분할
1. **패킷 목록**: No / Time / Source / Destination / Protocol / Length / Info
2. **패킷 상세**: 계층별 트리 (Frame → Ethernet → IP → TCP → 응용). 캡슐화 구조가 그대로 보임
3. **바이트**: 실제 16진수 데이터

### 캡처 필터 vs 디스플레이 필터
- 캡처 필터(BPF): 캡처 전에 설정, 저장 자체를 거름. 예: `host 10.10.10.20 and port 443`
- 디스플레이 필터: 캡처한 것 중에서 보여주기만 거름. 실무에서 주로 사용

### 자주 쓰는 디스플레이 필터
| 목적 | 필터 |
|---|---|
| 특정 호스트 | `ip.addr == 10.10.10.20` |
| 특정 포트 | `tcp.port == 25` |
| SYN만 (스캔 흔적) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| 거부된 연결 | `tcp.flags.reset == 1` |
| 재전송 (응답 없음/지연) | `tcp.analysis.retransmission` |
| DNS 질의 | `dns` |
| HTTP 요청 | `http.request` |
| TLS 접속 대상 (SNI) | `tls.handshake.type == 1` |
| ARP | `arp` |

### 핵심 기능
- **Follow → TCP Stream**: 한 연결의 대화를 처음부터 끝까지 재구성 (평문 프로토콜이면 내용이 다 보임)
- **Statistics → Conversations / Endpoints**: 누가 누구와 얼마나 통신했나 (스캔, 대량 전송 찾기)
- **Statistics → Protocol Hierarchy**: 어떤 프로토콜이 얼마나 오갔나

### 보안 관점 포인트
- TLS는 내용을 암호화하지만 **SNI(접속하려는 도메인)와 DNS 질의는 보통 평문**으로 보임 → 메타데이터는 노출됨
- SMTP에서 STARTTLS가 없으면 메일 본문이 평문으로 전송됨

## 4. 실무 예시: 메일이 안 나갈 때
`tcp.port == 25`로 필터를 건다.
- SYN만 반복되고 응답 없음 (재전송) → 중간에서 차단 중 (방화벽 또는 ISP의 25번 차단)
- SYN → RST → 상대 서버에 SMTP 서비스가 없거나 거부
- 연결된 뒤 `EHLO` 응답에 `STARTTLS`가 없음 → 평문 전송 위험

## 5. 실습 과제 (실습 PC 준비 후, SecLab 안에서만)
```bash
# 공격 측 VM → 대상 Ubuntu VM(10.10.10.20)
sudo nmap -sS -p 22,80,443 10.10.10.20   # SYN 스캔
nmap -sT -p 22,80,443 10.10.10.20        # Connect 스캔
sudo nmap -sU -p 53,161 10.10.10.20      # UDP 스캔

# 대상 VM에서 drop과 reject 비교
sudo ufw deny 8080/tcp     # drop  → nmap 결과: filtered
sudo ufw reject 8081/tcp   # reject → nmap 결과: closed
```
- 각 스캔을 Wireshark로 캡처해서 SYN / SYN-ACK / RST 흐름을 비교
- 대상 VM에서 `sudo tail -f /var/log/ufw.log`로 방어자 쪽 흔적 확인
- 산출물: 스캔 유형별 패킷 흐름 비교 write-up + 스크린샷

## 6. 회사 점검 과제 (조회만, 변경 없음)
- 방화벽 정책에서 **외부 → 내부 허용 규칙**을 목록화 (포트 / 대상 서버 / 용도 / 마지막 사용 시점) → 회사의 외부 공격 표면 목록
- 외부 방향 차단 규칙이 drop인지 reject인지 확인
- ⚠️ 외부에서 회사 공인 IP로 nmap 스캔은 하지 않음 (보안관제·ISP 탐지 대상, 승인 필요)

## 확인 퀴즈
1. 외부에서 nmap으로 스캔했더니 443은 open, 3389는 filtered, 8080은 closed로 나왔다. 각각 어떤 패킷이 오갔을까?
2. SYN 스캔이 Connect 스캔보다 웹 서버 액세스 로그에 덜 남는 이유는?
3. HTTPS로 접속한 사이트를 사내 관리자가 Wireshark로 보면 무엇을 볼 수 있고, 무엇을 볼 수 없는가?
4. Wireshark에서 한 IP가 1초에 수백 개 포트로 SYN을 보냈는데 SYN/ACK는 거의 없다. 어떤 상황이고, 어떤 필터로 찾을 수 있나?
