# 00. 랩 구축

## 원칙
- 공격 실습을 하는 랩은 업무망·운영 서비스와 **분리**한다 (운영 PC에서 포트포워딩이나 방화벽 설정을 바꾸지 않는다)
- 실제 조직 환경 점검은 **승인 → 범위 합의 → 수행** 순서로 진행한다. 읽기 전용 조회라도 정찰 행위와 구분되지 않기 때문

## 결정 사항 (2회차, 2026-11-25)
| 항목 | 결정 | 이유 |
|---|---|---|
| Hyper-V 랩 VM | 학습용 PC가 준비될 때까지 보류 | 메인 PC에서 상시 서비스 운영 중 (80/443 등 사용) |
| 학습용 PC 사양 | RAM 32GB 권장 (최소 16GB), SSD 500GB 이상, Windows Pro | DC, 클라이언트, Wazuh VM 동시 구동 |
| AWS 계정 | 5단계(클라우드 보안) 시작 직전에 가입 | 무료 플랜은 가입 후 6개월이면 종료되므로 |
| AWS Organizations/SCP 실습 | 클라우드 단계 맨 마지막으로 | Organizations 가입 시 유료 플랜으로 전환 |
| 회사 AD 조회 실습 | 선임자 승인 후 진행, 그 전에는 테스트 AD에서 연습 | 승인 없는 조회는 정찰과 같음 |

## 구축 예정
- [ ] 학습용 PC 준비
- [ ] Hyper-V `SecLab` 내부 스위치 + NAT (10.10.10.0/24)
- [ ] Ubuntu Server 24.04 VM (로그·SIEM)
- [ ] Windows 클라이언트 VM → 테스트 도메인 가입
- [ ] `topology.md` — VM 이름 / IP / 역할 / OS 표

```powershell
# 학습용 PC에서 실행 (관리자 PowerShell)
New-VMSwitch -Name "SecLab" -SwitchType Internal
New-NetIPAddress -IPAddress 10.10.10.1 -PrefixLength 24 -InterfaceAlias "vEthernet (SecLab)"
New-NetNat -Name "SecLabNAT" -InternalIPInterfaceAddressPrefix 10.10.10.0/24
```
