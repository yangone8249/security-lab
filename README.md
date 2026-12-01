# security-lab

클라우드 보안 엔지니어를 목표로 한 보안 학습 기록입니다.
모든 실습은 **공격 재현 → 탐지 → 방어 자동화** 흐름으로 정리하며, 공격 실습은 개인 랩 환경에서만 진행합니다.

## 배경
- 온프레미스 인프라 운영: AD, Exchange 2019, 방화벽/VPN, Hyper-V
- 백엔드 개발: Java/Spring Boot, JPA, Redis, Docker

## 커리큘럼 & 진행 현황
| # | 단계 | 폴더 | 상태 |
|---|---|---|---|
| 0 | 랩 구축 | [00-lab-setup](00-lab-setup) | ⏳ |
| 1 | 기초: 네트워크, Windows/Linux, 암호·PKI, 인증·인가 | [01-foundations](01-foundations) | ⏳ |
| 2 | 서버 점검·하드닝: KISA 가이드, CIS Benchmark | [02-hardening](02-hardening) | ⬜ |
| 3 | 공격 이해: OWASP Top 10, AD 공격 | [03-attack-understanding](03-attack-understanding) | ⬜ |
| 4 | 모니터링·탐지: Wazuh/ELK, Sysmon, Sigma, ATT&CK | [04-detection-monitoring](04-detection-monitoring) | ⏳ |
| 5 | 클라우드 보안: AWS IAM, 로깅, 위협 탐지, 데이터 보호, IaC, 자동 대응 | [05-cloud-security](05-cloud-security) | ⬜ |
| 6 | DevSecOps + AI 보안: CI 보안 스캔, OWASP LLM Top 10 | [06-devsecops-ai-security](06-devsecops-ai-security) | ⬜ |

⬜ 예정 · ⏳ 진행 중 · ✅ 완료

## 학습 기록
| 회차 | 날짜 | 단계 | 내용 | 기록 |
|---|---|---|---|---|
| 1 | 2026-11-25 | 1. 기초 | 보안 기본 틀 (CIA, AAA, 최소 권한, 심층 방어, 공격 표면, 공동 책임 모델) | [00-security-principles](01-foundations/00-security-principles.md) |
| 2 | 2026-11-25 | 0. 랩 구축 | 저장소 구조, 랩·AWS·회사 점검 진행 방식 결정 | [00-lab-setup](00-lab-setup/README.md) |
| 3 | 2026-11-26 | 1. 기초 | 네트워크 보안 ① TCP/IP를 공격자 눈으로 보기, Wireshark 읽는 법 | [01-tcp-ip-attacker-view](01-foundations/network/01-tcp-ip-attacker-view.md) |
| 4 | 2026-11-27 ~ 11-30 | 4. 모니터링·탐지 | 사내 서버 모니터링 Phase 1: 모니터링 서버 구축 + 보안 기본선 (ufw, SSH 키, Docker 127.0.0.1 바인딩, SSH 터널) | [01-phase1-monitoring-server](04-detection-monitoring/server-monitoring/01-phase1-monitoring-server.md) |

## 주요 산출물
<!-- 단계별 대표 결과물 링크를 여기에 추가 -->
- [사내 서버 모니터링·알림 시스템 구축](04-detection-monitoring/server-monitoring) — 오픈소스(Uptime Kuma·Zabbix·Wazuh) + Teams 알림, "외부 침입 가능" 전제의 다층 방어 설계 (진행 중)

## 원칙
- 공격 기법은 격리된 개인 랩에서만 실습
- 실제 조직의 IP·도메인·계정 등 식별 정보는 올리지 않음
