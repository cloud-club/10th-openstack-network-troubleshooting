# 6회차 제출 — 손수빈

> 계정: `cc03` · 작성일: 2026-11-30
> 

## 1. 읽기 핵심 (한 장)

- **SG도 마찬가지로 포트에 붙는다**: 규칙은 Neutron이 iptables로 번역해 **compute 노드**에 등록한다. 그래서 API의 규칙(`rule list`)과 노드의 실제 규칙(`iptables -S`)은 따로 확인해야 한다.
    - **API 쪽 확인:** `openstack security group rule list cc03-sg`
    - **노드 쪽 확인:** cmp01에서 `sudo iptables -S neutron-openvswi-o<10자>`
- **체인 순서(패킷이 노드의 iptables에서 거치는 경로)**: `FORWARD → neutron-filter-top → neutron-openvswi-FORWARD → sg-chain → i<10자>`(들어오는 방향) / `o<10자>`(나가는 방향, 중간에 `s<10자>`는 위조 방지).
    - 규칙에 안 맞으면 `sg-fallback`의 **DROP**이라 SSH는 timeout으로 보인다.
- **기본 규칙**: 새 SG에는 **egress 두 줄(IPv4·IPv6 전체 허용)이 처음부터** 있고 ingress는 없다. `RELATED,ESTABLISHED`는 SG 규칙보다 앞에서 RETURN되어 응답 패킷은 통과한다
- **SRE 4장**: SLI는 실측값, SLO는 목표, 100%는 목표로 삼지 않고 오류 예산을 둔다. 집계는 평균이 문제를 가리므로 **VM별로** 본다.

경로:

```
(VM→밖)  VM → tap → [ qbr: FORWARD→sg-chain→o→s ] → qvb → qvo → br-int
```

## 2. 받은 증상 · VM별 결과 표

**증상: B**

| VM | fixed IP | FIP | 노드 | ① FIP ping / SSH | ① 네임스페이스 SSH | ② 게이트웨이 `10.103.0.1` | ② 다른 VM | ② `8.8.8.8` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vm1 | `10.103.0.75` | `203.0.113.205` | cmp01 | OK / OK | OK | **실패** | **실패** | **실패** |
| vm2 | `10.103.0.118` | `203.0.113.156` | cmp02 | OK / OK | OK | **실패** | **실패** | **실패** |
| vm3 | `10.103.0.195` | 없음 | cmp01 | 해당 없음 | OK | **실패** | **실패** | **실패** |

## 3. 가설 · 검증 기록 ★

| # | 가설 (어디가 문제일 것 같다) | 확인 방법 (명령) | 결과 | 판단 |
| --- | --- | --- | --- | --- |
| 1 | OpenStack이 아는 규칙이 틀렸다 | ops01 `openstack security group rule list cc03-sg`, `port show` | ingress icmp·tcp/22 있음, **egress는 0개**. 세 포트 모두 `cc03-sg`. `updated_at` 11/24 12:58:24 KST | 유지 |
| 2 | 지난주와 같은 라우터·NAT 문제다 | 옆 VM ping, FIP 있는 VM 확인 | 같은 서브넷 옆 VM ping도 실패(라우터 안 거침), FIP 있는 vm1·vm2도 실패 | 기각 |
| 3 | 요청이 VM 노드까지 안 온다 | cmp01 `tcpdump -nei qvo…` | 들어오는 SSH 요청이 `qvo`에 보임 | 기각 |
| 4 | 걸러내는 곳이 `qvb`와 `tap` 사이다 | `qvo`·`qvb`·`tap` 동시 tcpdump | `tap`에 ICMP 10개, `qvb`·`qvo`에 ICMP 0개. 같은 `qvb`에서 SSH 응답은 지나감 | 유지 |
| 5 | qbr 구성이나 bridge netfilter가 이상하다 | `ip link show master qbr…`, `sysctl net.bridge.bridge-nf-call-iptables` | 멤버 qvb·tap 정상, `bridge-nf-call-iptables = 1` | 기각 |
| 6 | 노드의 체인에서 판정이 갈린다 | `iptables -S neutron-openvswi-o<10자>` / `i<10자>` (vm1~vm3) | `o` 체인 7줄에 **egress 허용 RETURN 없음**, ⑤`RELATED,ESTABLISHED` RETURN, ⑦`sg-fallback`. `i` 체인 ④icmp ⑤tcp/22. 세 VM 모두 같은 모양 | 유지 |
| 7 | 어느 줄에서 DROP되나 | `iptables -L neutron-openvswi-o<10자> -n -v` 전후 비교 | ping 20개 전후 ⑦ 52,289 → 52,315 (+26, 배경 증가 약 6 포함) | 유지 |
- **마지막으로 보인 장치 / 처음 안 보인 장치:** 나가는 ping은 `tapb88849a1-1c`까지 보이고 `qvbb88849a1-1c`부터 안 보인다. 둘 사이의 `o` 체인이 판정한다.
- **체인 번호표 (vm1 `iptables -L … --line-numbers`, vm2·vm3도 같은 모양):**
    
    `o` 체인 (VM → 밖, `neutron-openvswi-ob88849a1-1`)
    
    | 번호 | 내용 | 판정 |
    | --- | --- | --- |
    | ① | DHCP 클라이언트(브로드캐스트) | RETURN |
    | ② | `s` 체인(위조 방지)으로 점프 | 돌아옴 |
    | ③ | DHCP 클라이언트 UDP 68→67 | RETURN |
    | ④ | DHCP 서버 응답 UDP 67→68 | DROP |
    | ⑤ | `RELATED,ESTABLISHED` | RETURN |
    | ⑥ | `INVALID` | DROP |
    | ⑦ | `sg-fallback`으로 점프 | DROP |
    
    `i` 체인 (밖 → VM, `neutron-openvswi-ib88849a1-1`)
    
    | 번호 | 내용 | 판정 |
    | --- | --- | --- |
    | ① | `RELATED,ESTABLISHED` | RETURN |
    | ②③ | DHCP 응답 | RETURN |
    | ④ | `-p icmp` | RETURN |
    | ⑤ | `-p tcp --dport 22` | RETURN |
    | ⑥ | `INVALID` | DROP |
    | ⑦ | `sg-fallback`으로 점프 | DROP |

## 4. 원인 · 복구 방안

- **원인 (한 문장):** `cc03-sg`에 **egress 허용 규칙이 없어서**, 노드의 `o` 체인에도 허용 줄이 없고 VM이 먼저 시작하는 새 연결이 ⑦에서 `sg-fallback`의 DROP으로 끝난다.
- **이 증상으로 보인 이유:**
    - 들어오는 ping·SSH는 `i` 체인 ④⑤가 요청을 통과시키고, VM의 응답은 `o` 체인 ⑤ `RELATED,ESTABLISHED`로 통과한다. 새로 시작하는 연결만 막힌다
    - DHCP는 `o` 체인 ①③에서 명시적으로 허용되어 IP가 유지되고, Horizon에도 정상으로 보인다.
- **복구하려면 (제안만, 실행 안 함):** 규칙 복원 `openstack security group rule create --egress --ethertype IPv4 cc03-sg` (IPv6도 동일)
- **복구 후 확인:** VM 안에서 게이트웨이·옆 VM·`8.8.8.8` ping 성공, `o` 체인에서 ⑦ 카운터가 더 늘지 않음

## 5. SRE 세 질문

1. **사용자가 무엇을 겪었나:** VM에서 밖으로 새 연결이 안 된다. 들어오는 SSH·ping은 된다.
2. **어떤 증상으로 알아챘나:** 기존 프로브 중 VM이 먼저 시작하는 5·6·7번(E-W)과 8번(메타데이터)이 FAIL이고, 밖에서 들어오는 1~4번과 9번은 OK였다.
3. **운영자가 미리 볼 수 있었던 지표는:**
    - **SLI:** 각 VM 안에서 새로 시작하는 연결(게이트웨이·옆 VM·`8.8.8.8` ping)의 성공 비율, **VM별**
    - **Black-box:** 밖→VM의 TCP 22와 VM→게이트웨이의 새 연결을 따로 재는 프로브
    - **White-box:** `rule list`의 규칙 수와 노드의 `i`/`o` 체인 줄 수를 포트별로 대조

## 6. 한 줄 회고

- 이번에는 프로브에 확실하게 보여서 찾기 수월했던 거 같다!