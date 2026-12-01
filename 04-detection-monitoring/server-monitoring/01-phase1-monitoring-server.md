# Phase 1. 모니터링 서버 준비 + 보안 기본선

- 날짜: 2026-11-27 ~ 2026-11-30
- 단계: 4단계 모니터링·탐지 — [사내 서버 모니터링](README.md) Phase 1
- 결과: monitor01 구축 완료. 외부에 열린 문은 **관리자 PC에만 허용된 SSH(22) 하나**

## 1. 목표
- 모니터링 전용 리눅스 서버를 만들고, 컨테이너를 올리기 전에 **외부 노출을 전제로 한 보안 기본선**을 먼저 갖춘다.

## 2. 환경
| 호스트 | OS | IP | 역할 |
|---|---|---|---|
| monitor01 | Ubuntu Server 26.04 LTS | `<MON_IP>` (고정, **공인 IP**) | 모니터링 서버 (Docker) |
| 관리자 PC | Windows 11 | `<ADMIN_PC_IP>` | SSH 접속, SSH 터널로 웹 화면 접속 |

- 하드웨어: i5-11500 (6코어 12스레드) / RAM 16GB DDR4 / NVMe SSD 256GB / SATA HDD 1TB / 유선
- SSD = OS·Docker·DB / HDD = 백업용(추후 마운트)

## 3. 구축 과정

### 1-1. Ubuntu 설치 + 네트워크
- Rufus로 설치 USB 제작 (GPT / UEFI)
- BIOS: **Restore on AC Power Loss = Power On** → 정전 후 자동으로 켜짐 (상시 가동 서버 필수)
- 설치 옵션
  - Ubuntu Server (minimized 아님), 언어 English(에러 메시지 검색 용이)
  - Storage: SSD 전체 + LVM. **기본값은 SSD 일부(약 100GB)만 할당** → `ubuntu-lv`를 max 값으로 수정
  - OpenSSH server 설치 ✅ / Featured snaps에서 **docker snap 선택 안 함** (공식 Docker Engine과 충돌)
- 설치 후 netplan으로 고정 IP
  ```bash
  # cloud-init이 네트워크 설정을 덮어쓰지 않게
  sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
  #   network: {config: disabled}

  sudo nano /etc/netplan/50-cloud-init.yaml
  sudo chmod 600 /etc/netplan/50-cloud-init.yaml
  sudo netplan try        # 120초 안에 Enter 안 누르면 자동 롤백 → 원격 작업 시 안전장치
  ```
  ```yaml
  network:
    version: 2
    ethernets:
      <NIC>:
        dhcp4: false
        addresses:
          - <MON_IP>/24
        routes:
          - to: default
            via: <GATEWAY>
        nameservers:
          addresses:
            - <ISP_DNS_1>
            - <ISP_DNS_2>
  ```
  - DNS는 사내 PC들과 같은 ISP DNS 사용 → 사내 서버 이름 해석 불가 → **모니터링 대상은 IP로 등록**
- 시간대: `sudo timedatectl set-timezone Asia/Seoul` (알림·로그 시각 정확성)

### 1-2. SSH 원격 접속 + 하드닝
**① 방화벽 (ufw)** — 허용 규칙을 먼저 넣고, 방화벽은 나중에 켠다
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <ADMIN_PC_IP> to any port 22 proto tcp comment 'SSH from admin PC'
sudo ufw show added          # 켜기 전 규칙 점검
sudo ufw enable
sudo ufw status verbose
```
- 테스트할 때 기존 SSH 창은 닫지 않음 (막히면 `sudo ufw disable`로 복구)

**② SSH 키 인증 (ed25519)**
```powershell
# 관리자 PC (PowerShell)
ssh-keygen -t ed25519 -C "<user>-mainpc"
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard   # 클립보드로 복사
```
```bash
# monitor01
mkdir -p ~/.ssh && chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys     # 붙여넣기 (한 줄)
chmod 600 ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys   # 지문이 PC 키와 같은지 확인
```

**③ 비밀번호·root 로그인 끄기**
```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
#   PasswordAuthentication no
#   KbdInteractiveAuthentication no
#   PermitRootLogin no
sudo sshd -t                                                          # 문법 검사
sudo sshd -T | grep -iE "passwordauthentication|kbdinteractive|permitrootlogin"   # 최종값 확인
sudo systemctl restart ssh
```
- 파일명을 `00-`으로 시작한 이유: sshd는 `sshd_config.d/`를 **이름순**으로 읽고 **먼저 읽은 값**을 적용 → `50-cloud-init.conf`의 `PasswordAuthentication yes`보다 우선
- 검증: `ssh -o PubkeyAuthentication=no <user>@<MON_IP>` → `Permission denied (publickey)` ✅

### 1-3. Docker Engine
- Docker 공식 apt 저장소 등록 → `docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
- Ubuntu 기본 저장소의 `docker.io`, snap docker는 쓰지 않음 (비공식 패키지 충돌)
- `sudo usermod -aG docker $USER` → docker 그룹은 **사실상 root 권한**. 키로만 접속되는 관리 계정 1개만 소속

### 1-4. 보안 기본선
**① Docker 공개 포트 기본값을 127.0.0.1로 + 로그 크기 제한**
```bash
sudo nano /etc/docker/daemon.json
python3 -m json.tool /etc/docker/daemon.json   # JSON 문법 검사 (틀리면 Docker가 안 뜸)
sudo systemctl restart docker
```
```json
{
  "ip": "127.0.0.1",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```
- 이유: Docker가 공개한 포트는 **ufw 규칙을 우회**함 + 서버가 공인 IP → 실수로 `-p 8080:80`만 써도 인터넷에 노출될 수 있음. 기본 바인딩을 내부 전용으로 바꿔 실수를 막음
- 로그 제한: 컨테이너당 최대 30MB → 로그가 디스크를 가득 채우는 장애 예방

**② 노출 차단 검증 (nginx 테스트)**
```bash
docker run -d --name porttest -p 8080:80 nginx   # 일부러 IP 지정 없이
ss -tlnp | grep 8080                              # 127.0.0.1:8080 만 보여야 함
curl -s http://127.0.0.1:8080 | head -n 4         # 서버 내부에서는 응답
docker rm -f porttest && docker rmi nginx
```
| 접속 방법 | 결과 |
|---|---|
| 서버 안에서 `curl 127.0.0.1:8080` | ✅ |
| 관리자 PC 브라우저 → `<MON_IP>:8080` | ❌ (차단) |
| `ssh -L 8080:127.0.0.1:8080 <user>@<MON_IP>` 후 브라우저 → `localhost:8080` | ✅ |

**③ 자동 보안 업데이트**
```bash
sudo dpkg-reconfigure -plow unattended-upgrades   # Yes
cat /etc/apt/apt.conf.d/20auto-upgrades           # 두 값 모두 "1"
cat /var/run/reboot-required                      # 재부팅 필요 여부 (자동 재부팅은 끔 → 월 1회 점검일에 수동)
```

## 4. 트러블슈팅: SSH 키 인증이 계속 실패 (비밀번호를 요구)
- 증상: 키를 등록했는데도 `<user>@<MON_IP>'s password:` 표시
- `ssh -v`: 클라이언트는 키를 제시(`Offering public key`)했지만 서버가 거절(`Authentications that can continue: publickey,password`)
- `ssh-keygen -lf ~/.ssh/authorized_keys` → `is not a public key file`
- `cat -A`로 숨은 문자 확인
  ```
  M-oM-;M-?ssh-ed25519 AAAA... <user>-mainpc^M$
  ```
  - 앞의 `M-oM-;M-?` = **UTF-8 BOM** (EF BB BF)
  - 끝의 `^M` = **CR** (Windows 줄바꿈)
- 원인: PowerShell 파이프(`type key.pub | ssh ... "cat >> authorized_keys"`)로 보낼 때 BOM과 CR이 붙음
- 해결
  ```bash
  sed -i '1s/^\xEF\xBB\xBF//; s/\r$//' ~/.ssh/authorized_keys
  ```
- 교훈: Windows → Linux로 텍스트를 옮긴 뒤 설정이 이유 없이 안 먹히면 `cat -A`부터 확인. 설정 파일은 서버에서 직접 타이핑하거나 클립보드로 붙여넣기

## 5. 개념 정리
**SSH 키 인증**
- 개인키(열쇠)는 PC에만, 공개키(자물쇠)는 서버에. 개인키는 **전송되지 않고**, 서버가 낸 문제에 대한 서명만 보냄
- SSH 키 = "어느 PC에서" 증명 / passphrase = "그 PC 앞의 누가" 증명 (PC에 있는 키 파일을 지키는 금고 비밀번호, 서버로 전송 안 됨)
- 비밀번호 로그인을 꺼야 효과가 완성됨 (키 **또는** 비밀번호 → 키**만**)

**SSH 로컬 포트 포워딩 (`ssh -L 내PC포트:서버안주소:서버안포트`)**
```
[PC 브라우저] → localhost:8080 (PC 자신)
   → [PC의 ssh] → 암호화된 SSH 통로(22번)
   → [서버의 sshd] → 서버 안에서 127.0.0.1:8080 으로 연결
   → [컨테이너] "자기 자신이 불렀네" → 응답
```
- 브라우저의 `localhost` = PC 자신 / `-L` 가운데 `127.0.0.1` = 서버 자신
- 웹 관리 화면에 취약점이 있어도, 공격자는 SSH(관리자 PC IP + 키)를 통과하지 못하면 도달할 수 없음

## 6. 배운 점 & 실무 적용
- 사내망이라도 **공인 IP가 할당된 서버**는 인터넷에 직접 노출된 것으로 보고 설계해야 함
- 방화벽 작업은 "허용 먼저, 활성화 나중" + "기존 세션 유지"로 스스로 잠기는 사고를 막음 (`netplan try`도 같은 원리의 안전장치)
- Docker의 ufw 우회는 놓치기 쉬운 구멍 → 데몬 기본값(`"ip": "127.0.0.1"`)으로 실수를 원천 차단
- 다층 방어: 방화벽(누가 오나) → 키 인증(무엇을 가졌나) → 비밀번호 차단 → 내부 바인딩 + 터널(서비스 비노출)

## 7. 다음 단계 (Phase 2)
- Teams Workflows 웹후크 생성 (유료 계정, 표준 트리거)
- Uptime Kuma를 docker compose로 설치 (포트는 127.0.0.1에만, 비밀값은 `.env`)
- SSH 터널로 접속 → Teams·메일 알림 연동 → 서버별 ping·포트·HTTP·SSL 모니터 등록 → 장애 테스트
