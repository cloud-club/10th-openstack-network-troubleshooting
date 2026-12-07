# 7회차 제출 — 손수빈

> 계정: `cc03` · 작성일: 2026-12-07
> 

## 1. 읽기 핵심 (한 장)

- **라우터도 API와 노드를 따로 본다**: `router show`는 ACTIVE여도 노드 `qrouter`의 `qg`가 DOWN일 수 있다. 순서는 `qg`와 default route → 게이트웨이 ping이다.
- **NAT은 라우터를 지날 때만 관여한다**: 같은 네트워크 VM끼리 안 되는 것은 NAT으로 설명되지 않는다.
- **`br-tun`은 들어오는 터널 패킷을 table 0에서 먼저 분류한다**: VNI와 들어온 터널 포트로 `drop`도 걸 수 있다. 이번 실습으로 직접 확인했다. 책 예시는 VLAN이고 우리 환경은 VXLAN이다.
- **SRE 14장**: 역할을 나누고 시스템 변경은 작업 담당만 한다. 우선순위는 피해 확산 차단, 서비스 복구, 증거 보존이다. **12장**: 부정적인 결과도 가설을 좁힌다.

경로 (이번 증상):

```
(다른 노드 VM)  vm1 → qbr → br-int → br-tun(cmp01) ═VXLAN═ br-tun(cmp02) → br-int → qbr → vm2   (라우터 안 거침)
(VM → 밖)       VM → br-tun ═VXLAN═ net01 → qr → [NAT] → qg → br-ex → veth-ext → veth-gw
```

## 2. 받은 증상 · VM별 결과 표

**신고:** "내 VM 전부 외부 접속이 안 됩니다."

| VM | fixed IP | FIP | 노드 | ① FIP ping (net01) | ② 게이트웨이 `10.103.0.1` | ② 같은 노드 VM | ② 다른 노드 VM | ② `203.0.113.1`·`8.8.8.8` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vm1 | `10.103.0.75` | `203.0.113.205` | cmp01 | **실패** (0/3) | 3/3 | →vm3 3/3 | →vm2 **0/3** | **0/3**, curl 000 |
| vm2 | `10.103.0.118` | `203.0.113.156` | cmp02 | **실패** (0/3) | 3/3 | 해당 없음 | →vm1·vm3 **0/3** | **0/3**, curl 000 |
| vm3 | `10.103.0.195` | 없음 | cmp01 | 해당 없음 | 3/3 | →vm1 3/3 | →vm2 **0/3** | **0/3**, curl 000 |
- **신고에 없던 증상:** 다른 노드 VM끼리도 통신 불가
- **Grafana:** FIP 프로브(1·2·3번)는 12/02 **01:30에 FAIL,** 4번(qrouter→VM)은 계속 OK

## 3. 가설 · 검증 기록 ★

| # | 가설 (어디가 문제일 것 같다) | 확인 방법 (명령) | 결과 | 판단 |
| --- | --- | --- | --- | --- |
| 1 | VM 쪽 SG | VM 안 ping | 같은 노드 VM과 `10.103.0.1`은 3/3 성공 | 기각 |
| 2 | 라우터 NAT 규칙이 빠졌다 | qrouter `iptables -t nat -S`  | FIP DNAT·SNAT와 기본 SNAT 모두 있음 | 기각 |
| 3 | `qg`(라우터 바깥쪽)가 문제다 | qrouter `ip -br addr`·`ip route`, `ip -d link`, `ovs-vsctl get Interface qg-…` |  `qg-5801a520-01` **DOWN**, `ip route`에 default·`203.0.113.0/24` 없음, 게이트웨이 ping `Network is unreachable` | **유지** |
| 4 | compute↔net01 터널이 문제다 | VM 안 `10.103.0.1` ping, Grafana 4번 | 세 VM 모두 3/3, 4번 OK | 기각 |
| 5 | 두 compute 노드 사이에서 막힌다 | cmp01·cmp02에서 장치별 `tcpdump -c`  | cmp01 `tap`·`qvb`·`qvo`에 ICMP 5개씩, cmp02 `qvo`·`qvb`·`tap`은 **0개** | 유지 |
| 6 | 도착 전에 막힌다 (터널 설정·underlay 등) | `ovs-vsctl get Interface vxlan-…` options, `eth0`에서 VNI 필터 `tcpdump -c` , `iptables -S` | `remote_ip` 쌍이 서로 맞음. cmp01 `eth0` 송신 8개가 cmp02 `eth0`에 같은 시각 도착, drop 0. `4789`·`192.168.0.21` 방화벽 규칙 없음 | 기각 |
| 7 | cmp02 `br-tun` 안에서 버려진다 | `ovs-ofctl dump-flows br-tun table=0` | 양 노드에 `tun_id=0x8a`(내 VNI 138)를 상대 compute 터널에서 받으면 버리는 플로우 | **유지** |

**원인 B의 플로우** (`cookie=0x5717`, `priority=100`, `actions=drop`)

| 노드 | 조건 |
| --- | --- |
| cmp01 | `tun_id=0x8a,in_port=4` (`vxlan-c0a80016`, cmp02행) |
| cmp02 | `tun_id=0x8a,in_port=5` (`vxlan-c0a80015`, cmp01행) |

## 4. 원인 · 복구 방안

- **원인 2개:**
    - **A:** net01 `qrouter`의 `qg-5801a520-01`이 DOWN이라 `203.0.113.0/24`·default 경로가 없고 FIP 주소의 ARP에도 답하지 못한다 → FIP로 들어오기와 VM에서 나가기가 모두 실패한다.
    - **B:** cmp01·cmp02 `br-tun` table 0의 drop 플로우 두 줄이 내 네트워크(VNI 138)의 compute↔compute 터널 패킷을 버린다 → 다른 노드 VM끼리 통신이 안 된다.
- **이 증상으로 보인 이유:**
    - 같은 노드 VM끼리는 한 노드 안에서 끝난다. `10.103.0.1`과 4번 프로브(qrouter→VM)는 net01↔compute 터널만 지나므로 B에 걸리지 않는다.
    - 신고에는 외부 접속(A)만 나왔고 B는 숨은 증상이었다. Grafana 5~9번이 회색이어서 B가 FAIL로 드러나지 않았다.
- **복구하려면:**
    1. **A:** `qg-5801a520-01`을 UP으로 되돌리고 `ip route`에 `203.0.113.0/24`와 default가 돌아오는지 본다.
    2. **B:** cmp01·cmp02 `br-tun`에서 위 drop 플로우 두 줄(`cookie=0x5717`)만 제거한다.
- **복구 후 확인:**
    - **A만 고친 뒤:** net01→FIP ping·SSH, qrouter→`203.0.113.1`, VM→`8.8.8.8` 성공, Grafana 1~3번 OK. **다른 노드 VM끼리 ping은 아직 실패해야 한다.**
    - **전부 고친 뒤:** 2번 표의 실패 칸이 모두 성공. `br-tun` table 0에 `tun_id=0x8a` drop 줄이 없다.

## 5. SRE **세 질문**

1. **사용자가 무엇을 겪었나:** 외부 접속 실패(FIP로 들어오기, VM에서 나가기)와, 신고에 없던 다른 노드 VM끼리 통신 실패.
2. **어떤 증상으로 알아챘나:** 1~3번(FIP) 프로브가 12/02 01:30부터 FAIL. 5~9번은 FAIL이 아니라 측정 불가(회색)여서 B를 알려주지 못했고, 4번은 계속 OK였다.
3. **운영자가 미리 볼 수 있었던 지표는:**
    - **SLI:** 각 VM 안에서 새로 시작하는 연결(같은 노드 VM, 다른 노드 VM, 게이트웨이, 외부)의 성공 비율, **VM별·목적지별**
    - **Black-box:** 같은 노드 쌍과 다른 노드 쌍을 양방향으로 따로 재는 프로브
    - **White-box:** `qg` 관리 상태를 API와 대조, `br-tun` table 0에 `drop` 플로우가 있는지와 `n_packets` 증가

## 6. 한 줄 회고

- 신고에 없던 문제가 ping으로 바로 확인되는 증상이어서 찾았지만, 큰 패킷만 실패하거나 간헐적으로만 끊기는 문제였다면 놓쳤을 수도 있을 거 같다.(눈에 잘 안 보였다면?)
- 책에서 계속 뭐든 API와 노드를 따로 확인하라고 해서 관련 이슈도 찾아보았다.(이번에도 라우터는 API상 ACTIVE였지만 노드의 `qg`는 DOWN이었음) 이슈 트래커에도 게이트웨이 포트가 DOWN에 머물러 FIP가 안 되는 사례가 있고 반대로 API상 DOWN이어도 실제로는 정상인 사례도 있어서, 중요한 포인트긴 한 거 같다.