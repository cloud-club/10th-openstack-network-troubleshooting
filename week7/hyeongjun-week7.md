# 7회차 제출 — hyeongjun

> 계정: `cc01` · 작성일: 2026-12-07 (**늦은 제출** — 마감 12/06, 측정은 12/07 20:13~20:27 KST)
> 신고: "VM에서 밖으로 나가는 연결이 전부 안 됩니다."
> 결론: **원인은 독립된 두 개** — ① `cc01-sg` egress 규칙 삭제(compute, SG) ② qrouter `snat` 체인의 GW IP SNAT 줄 삭제(net01, NAT). ①이 ②를 가리고 있었다.

## 0. 2~6회차 정리 — 내가 직접 확인한 정상 경로와 장애 지점

```
                                  [cmp01 / cmp02]                                              [net01]
 VM ─ tap ─[qbr: SG iptables]─ qvb ═ qvo ─ br-int ─ br-tun ══VXLAN══ br-tun ─ br-int ─┬─ qdhcp (dnsmasq)
       ▲6회차              ▲2회차                       ▲3회차                         │   ▲4회차
       SG egress 0개       qvb가 qbr에서 빠짐            cmp02 table0 drop flow          └─ qrouter: qr ─[NAT]─ qg ─ br-ex ─ 외부
                                                                                                   ▲5회차(재현 안 됨) / 7회차 SNAT 줄 삭제
```

| 회차 | 구간 | 장애 지점 (직접 확인) | 결정적 증거 | 증상 모양 |
| --- | --- | --- | --- | --- |
| 2 | VM 옆 L2 (cmp02) | `qvba49896ed-e5`가 `qbra49896ed-e5` 멤버에서 빠짐 | `bridge link`에 tap 한 줄만, qvb에 `master` 없음 | vm2만 ICMP·TCP **전부** 실패 (프로토콜 무관 = L2) |
| 3 | 노드 간 터널 (cmp02 br-tun) | table 0 `priority=30000, tun_id=0x32d, in_port=5 actions=drop` | 카운터 +4/ping, 정상 규칙(priority 1)은 변화 없음 | cmp01↔cmp02만 실패, 같은 노드·net01↔cmp02는 정상 |
| 4 | DHCP (net01 qdhcp) | qdhcp INPUT의 `study-w4a-cc01` MAC 화이트리스트 + udp/67 DROP | tap에 DISCOVER 8개 도착, dnsmasq 로그 0줄 | 새 VM(vm4)만 IP 못 받음 (169.254.x.x), 기존 VM은 정상 |
| 5 | 라우터/NAT (net01 qrouter) | 측정 시점에 이미 복구 — **정상 기준선만 확보** | nat 테이블: DNAT 2쌍, float-snat 2줄, **snat(GW IP) 2줄** | — |
| 6 | SG (cmp01, qbr) | `cc01-sg` egress 규칙 0개 → o 체인 7번 `sg-fallback` | tap엔 보이고 qvb엔 안 보임, fallback 카운터 증가 | 들어오는 방향 정상, VM이 시작하는 통신 전부 실패 |

> 교훈: 같은 "안 된다"라도 **프로토콜 무관(L2)·노드 쌍 한정(터널)·신규 VM 한정(DHCP)·방향 한정(SG/NAT)** 으로 모양이 다르고, 그 모양이 의심 구간을 정한다. 이번 7회차는 **5회차 기준선(snat 2줄)** 이 있었기 때문에 두 번째 장애를 찾을 수 있었다.

## 0-1. 내 환경 메모

| 항목 | 값 |
| --- | --- |
| 라우터 | `cc01-router` · ACTIVE · GW `203.0.113.100` · `enable_snat: true` · **updated_at 2026-10-26** (생성 후 변경 없음) |
| 라우터 네임스페이스 (net01) | `qrouter-5ec32c60-6a9b-47cc-bb1d-9266a120bf27` · `qr-fff49bcc-fa` 10.101.0.1/24 · `qg-ead8ef8d-f0` 203.0.113.100/24 + .214/32 + .178/32 |
| SG | `cc01-sg` · **updated_at 2026-12-01T16:19:55Z = KST 12/02 01:19:55** |
| vm1 (cmp01) | 10.101.0.15 · FIP 203.0.113.214 · 포트 `3a5bc23b-2d…` |
| vm2 (cmp02) | 10.101.0.7 · FIP 203.0.113.178 · 포트 `a49896ed-e5…` |
| vm3 (cmp01) | 10.101.0.180 · **FIP 없음** · 포트 `6925aa2d-0f…` · o 체인 `neutron-openvswi-o6925aa2d-0` |

> 참고 자료 공개: 운영진의 `docs/net01-oom-20261202.md`에 "cc01 5A / 6B 재주입"이라는 표기가 있어 **장애가 둘일 수 있다는 힌트**로 읽었다. 결론은 아래의 직접 관찰로만 내렸다. 또 OOM으로 net01이 멈췄던 기간(12/02 15시경 ~ 12/03 17:18)과 이번 측정(12/07)은 겹치지 않는다.

## 1. 읽기 핵심 (한 장)

**고른 두 구간: 6장(라우터·FIP·NAT) + 8장(SG·iptables)** — 신고가 "나가는 방향"이라 VM 쪽(SG egress)과 라우터 쪽(SNAT) 두 관문이 모두 후보였다.

- **나가는 패킷은 관문을 두 번 지난다.** compute의 qbr에서 SG o 체인(egress 허용 여부) → net01 qrouter에서 POSTROUTING SNAT(주소 바꾸기). 두 관문은 서로 다른 노드·다른 에이전트(OVS agent / L3 agent)가 관리하므로 **독립적으로 고장 날 수 있다.**
- **앞 관문이 막히면 뒤 관문은 관찰되지 않는다.** VM에서 보낸 패킷이 qbr에서 죽으면 qrouter의 NAT는 한 번도 실행되지 않는다. 그래서 "VM에서 ping"이라는 한 종류의 실험만으로는 뒤 관문의 상태를 알 수 없다 → **정적 비교(기준선 diff)** 와 **앞 관문을 건너뛰는 실험(라우터 네임스페이스에서 직접 송신)** 이 필요했다.
- **SNAT는 두 갈래다.** FIP 있는 VM은 `float-snat`(자기 FIP), 없는 VM은 `snat`의 `-o qg -j SNAT --to-source <GW IP>`. 힌트의 "FIP 있는 VM과 없는 VM을 같은 조건으로 비교"는 이 두 갈래를 가르는 실험이다.
- **API에 없는 변경은 API로 안 보인다.** 라우터 `updated_at`이 10/26 그대로인데 노드의 nat 테이블은 바뀌어 있었다. 반대로 SG 변경은 API(`updated_at`)에 남았다. → 장애 위치에 따라 **볼 곳(API vs 노드)** 이 다르다.
- **SRE 14장 (Managing Incidents):** 장애 대응에서 역할(지휘·실행·기록·소통)을 나누고, 상태를 **살아 있는 문서**로 남기며, 원인 규명보다 **영향 완화를 먼저** 한다. 단 이번처럼 복구(에이전트 재동기화)가 증거를 지워 버리는 경우에는 **복구 직전 증거 스냅샷**이 먼저다.
- **SRE 12장 (선택):** "라우터 NAT 단독" 가설은 게이트웨이 ping 실패라는 **부정적 결과 하나**로 바로 폐기됐다. 반대로 "SG 단독" 가설은 모든 VM 관찰과 맞았지만 그것이 **다른 원인이 없다는 증거는 아니었다.**

## 2. 받은 증상 (요청별 재현 조건)

| 시각 (KST) | 위치 | 요청 | vm1 (FIP) | vm2 (FIP) | vm3 (FIP 없음) |
| --- | --- | --- | --- | --- | --- |
| 20:19:54 | net01 호스트 | FIP ping `-c3` | ✅ 3/3 | ✅ 3/3 | — |
| 20:19:54 | net01 호스트 | FIP SSH | ✅ OK | ✅ OK | — |
| 20:20:06 | net01 qrouter | fixed IP SSH (아래 루프 진입) | ✅ | ✅ | ✅ |
| 20:20:06 | VM 안 | `ping -c3` 게이트웨이 10.101.0.1 | ❌ 0/3 | ❌ 0/3 | ❌ 0/3 |
| 20:20:06 | VM 안 | `ping -c3` 옆 VM | ❌ (→.180) | ❌ (→.15, →.180) | ❌ (→.15) |
| 20:20:06 | VM 안 | `ping -c3 8.8.8.8` | ❌ 0/3 | ❌ 0/3 | ❌ 0/3 |
| 20:20:06 | VM 안 | `ping -c3` 자기 자신 (대조군) | ✅ 3/3 | — | ✅ 3/3 |

> 정리: **VM이 시작하는 통신은 VM·목적지·FIP 유무와 무관하게 전부 실패**, 들어오는 통신(FIP·내부 모두)은 전부 성공. 이 단계에서는 FIP 있는 VM과 없는 VM의 차이가 **보이지 않았다.**
> 미측정: 패킷 크기별(큰 패킷) 테스트, Grafana 프로브 색 — 이번 측정에서 보지 못했다.

## 3. 가설 · 검증 기록 ★

경로 (VM → 외부): **VM → tap → qbr(SG o 체인) → qvb ═ qvo → br-int → (br-tun) → net01 br-int → qr → qrouter(POSTROUTING SNAT) → qg → br-ex → 외부**

| # | 가설 | 예측되는 결과 | 확인 방법 (명령) | 실제 결과 | 판단 | 남은 미설명 현상 |
| --- | --- | --- | --- | --- | --- | --- |
| H1 | 라우터 NAT 고장 **하나**가 원인 | 라우터 안쪽(게이트웨이·옆 VM)은 성공, 8.8.8.8만 실패 | VM 안 3단계 ping (20:20) | 게이트웨이·옆 VM도 실패 | **폐기** (단독 원인으로는) | — |
| H2 | VM 옆 L2·터널 고장 (2·3회차형) | qrouter→VM SSH도 실패 | `ip netns exec qrouter… ssh cirros@<fixed>` | 3대 모두 SSH 성공 (cmp02의 vm2 포함) | **폐기** | — |
| H3 | 라우터·FIP의 **API 설정**이 바뀌었다 | router/FIP 값 변화, updated_at 갱신 | `openstack router show` · `openstack floating ip list` | ACTIVE, GW .100, `enable_snat true`, FIP 2개 정상, **updated_at 10/26 그대로** | **폐기** | — |
| H4 | SG egress 규칙 삭제 (6회차 B 재주입) | 모든 VM·목적지 실패, 들어오는 방향 정상, o 체인 fallback 카운터 증가 | `openstack security group rule list cc01-sg` · `… show -c updated_at` · cmp01 `iptables -S/-L neutron-openvswi-o6925aa2d-0` | **egress 0개**(ingress tcp22·icmp만), updated_at = KST 12/02 01:19:55. o 체인에 RETURN 허용 줄 없이 5번 ESTABLISHED → 7번 fallback. vm3에서 GW ping 5개 전후 **fallback +5 pkts / +420 bytes (=5×84B)** | **채택 (원인 ①)** | 2단계 관찰은 전부 설명됨. **하지만 H5의 정적 결과는 설명 못 함** |
| H5 | "H4 하나로 끝" — 라우터는 정상이다 | qrouter nat 테이블 = 5회차 기준선과 동일 | `ip netns exec qrouter… iptables -t nat -S` (20:2x) | DNAT 2쌍·float-snat 2줄·점프는 같음. **`neutron-l3-agent-snat`에 GW IP SNAT 줄 0개** (기준선 2줄) — `-j float-snat` 한 줄만 남음 | **수정** → "원인이 하나"라는 전제 폐기 | 빠진 snat 줄 |
| H6 | 빠진 snat 줄 때문에 **FIP 없는 트래픽은 주소 변환 없이** 나간다 | SG를 거치지 않는 출발지(10.101.0.1)로 보내면 실패하고, qg에 내부 주소가 그대로 보인다 | ① `ip netns exec qrouter… ping -c3 8.8.8.8` (src .100) ② `… ping -c3 -I 10.101.0.1 8.8.8.8` ③ ② 동안 `tcpdump -ni qg-ead8ef8d-f0 'icmp and host 8.8.8.8'` (20:24~20:25) | ① ✅ 3/3 ttl 113 ② ❌ 0/3 ③ `IP 10.101.0.1 > 8.8.8.8: ICMP echo request` ×3, **reply 0** | **채택 (원인 ②)** | 없음 |
| H7 | 외부망·인터넷 자체 장애 | 라우터에서 보내도 실패 | H6 ① | 성공 | **폐기** | — |

### 왜 두 개이고, 왜 하나로 보였나

```
        vm1/vm2 (FIP) ──┐                                    ┌─ float-snat → src .214/.178 ✅ (정상)
                        ├─ qbr SG o체인 ──✖── (여기까지 안 옴) ─┤
        vm3 (FIP 없음) ──┘   원인 ①: egress 0개          qrouter └─ snat (GW .100) ✖ 원인 ②: 줄 삭제
                             → fallback DROP                    → 10.101.0.180 그대로 qg로 나감 → 응답 없음
```

- 원인 ①은 **compute(qbr)**, 원인 ②는 **net01(qrouter)**. 노드·에이전트·변경 경로(API vs 노드 직접)가 모두 다르다 → **하나의 원인으로 묶을 수 없다.**
- ①이 VM 출발 패킷을 전부 qbr에서 버리므로 ②는 VM 실험으로는 절대 관찰되지 않는다. 그래서 VM 관찰만 보면 H4가 "모든 것을 설명"하는 것처럼 보였다.
- ②의 영향 범위는 **FIP 없는 VM(vm3)의 외부 통신**. vm1·vm2는 `float-snat`이 살아 있어 영향 없음 — 힌트의 "FIP 있는 VM과 없는 VM 비교"가 가리킨 차이.

### 빠진 줄 (API ↔ 노드 짝짓기)

| 근거 | 기대되는 노드 규칙 (`neutron-l3-agent-snat`) | 실제 |
| --- | --- | --- |
| 라우터 `enable_snat: true`, GW 203.0.113.100 | `-o qg-ead8ef8d-f0 -j SNAT --to-source 203.0.113.100 --random-fully` | **없음** |
| 〃 (FIP hairpin 등 DNAT된 연결) | `-m mark ! --mark 0x2/0xffff -m conntrack --ctstate DNAT -j SNAT --to-source 203.0.113.100 --random-fully` | **없음** |
| FIP 2개 | `-j neutron-l3-agent-float-snat` + float-snat 2줄 | 있음 |

> 기대 규칙의 정확한 문자열은 Neutron L3 agent의 표준 형태로 적었다. 5회차(11/28)에는 "snat(GW IP) 2줄 존재"까지 기록했다.

## 4. 원인 · 복구 방안

복구는 실행하지 않았다.

- **원인 (한 문장):**
  1. `cc01-sg`의 기본 egress 규칙(IPv4·IPv6 any)이 삭제되어 compute의 qbr에서 VM이 시작하는 모든 NEW 패킷이 o 체인 `sg-fallback`으로 버려지고,
  2. 이와 별개로 net01 qrouter의 `neutron-l3-agent-snat` 체인에서 GW IP SNAT 줄이 삭제되어 FIP 없는 VM의 외부 통신이 주소 변환 없이 나간다.
- **되는 것이 되는 이유:** 들어오는 SSH·ping은 i 체인 허용 규칙(tcp 22·icmp)으로 들어가고 응답은 o 체인 5번 ESTABLISHED RETURN으로 나간다. FIP 경로의 DNAT·float-snat 규칙은 그대로이므로 FIP 접속도 정상.

### 복구 순서와 이유

| 순서 | 대상 | 방법 (운영진) | 이유 |
| --- | --- | --- | --- |
| 0 | 증거 보존 | 복구 **전**에: `openstack security group rule list cc01-sg` / `ip netns exec qrouter… iptables-save` / cmp01 `iptables -L neutron-openvswi-o6925aa2d-0 -n -v` / qg tcpdump 결과를 시각과 함께 저장 | ②는 L3 agent가 라우터를 다시 동기화하면 **흔적 없이 사라진다** (OOM 사후 정리에서 net01 재부팅만으로 net01 쪽 장애가 풀린 것과 같은 이유) |
| 1 | 원인 ① SG | `openstack security group rule create --egress --ethertype IPv4 cc01-sg` / `… --ethertype IPv6 cc01-sg` | **영향 범위가 가장 큼**(3대 전부, 모든 목적지). 앞 관문이라 이걸 고쳐야 ②를 VM 관찰로 검증할 수 있다. 범위가 `cc01-sg` 하나로 한정된다 |
| 2 | 원인 ② SNAT | 운영진이 qrouter-5ec32c60… 네임스페이스에 빠진 두 줄을 L3 agent 형식 그대로 되돌리거나, `cc01-router`만 대상으로 L3 agent 재동기화 | 영향이 vm3 외부 통신으로 작다. **에이전트 재시작·전체 reconfigure는 다른 슬롯에 주입된 장애까지 되돌릴 수 있으니** 라우터 하나로 범위를 한정한다 |

> 운영 메모: OOM 사후 정리에 "cc01 6B를 다시 건드리면 SG 체인이 다시 써져 cc04 6A가 지워질 수 있음"이라고 되어 있다. 1단계도 세션에서 운영진이 다른 슬롯 영향을 확인하면서 진행해야 한다.

### 복구 후 확인 (원인이 둘이므로 단계마다 남아야 할 증상이 다르다)

| 시점 | vm1·vm2 → GW / 옆 VM / 8.8.8.8 | vm3 → GW / 옆 VM | **vm3 → 8.8.8.8** | 라우터 `ping -I 10.101.0.1 8.8.8.8` | 확인 근거 |
| --- | --- | --- | --- | --- | --- |
| 현재 | ❌ / ❌ / ❌ | ❌ / ❌ | ❌ | ❌ | — |
| ① SG만 복구 후 | ✅ / ✅ / ✅ | ✅ / ✅ | **❌ (남아야 정상)** | ❌ | o 체인에 egress RETURN 줄 생김 · qg 캡처에 **`10.101.0.180 > 8.8.8.8`**(변환 안 됨)·reply 없음 |
| ①+② 복구 후 | ✅ | ✅ | ✅ | ✅ | nat `snat` 체인에 GW IP 줄 2개 · qg 캡처에 **`203.0.113.100 > 8.8.8.8`** 와 reply |

> ① 후에도 vm3의 8.8.8.8이 **성공한다면** 내 두 번째 원인 판단이 틀린 것이다 (다른 경로로 SNAT되고 있다는 뜻) — 이 표가 가설의 반증 조건이다.
> 예측(미검증): ② 상태에서는 vm3 → vm1 FIP(203.0.113.214) 같은 FIP hairpin도 두 번째 줄이 없어 실패할 것으로 본다.

## 5. SRE

**장애 중 역할 (14장)**

| 역할 | 누가 | 이번 장애에서 할 일 |
| --- | --- | --- |
| 지휘 (IC) | 당번 운영자 1명 | 원인이 둘이라는 판단과 복구 순서(SG → SNAT) 결정, 범위를 `cc01` 리소스로 한정 |
| 실행 (Ops) | net01·compute 담당 | 증거 스냅샷 후 ① → 확인 → ② → 확인 |
| 기록 (Scribe) | 실행자가 아닌 1명 | **시각·노드·명령·결과** 순서로 타임라인 기록 (이 문서의 2·3번 표 형식). 특히 "① 후 vm3 8.8.8.8은 실패해야 한다" 같은 **예측과 실제**를 나란히 |
| 소통 | 1명 | 사용자에게 "VM에서 밖으로 나가는 통신 장애, 들어오는 접속은 정상" 공지, 단계별 복구 상황 공유 |

- **먼저 복구할 것:** 원인 ① SG — 3대 전부의 모든 나가는 통신(업데이트·DNS·API 호출 등)이 막힌 상태라 사용자 영향이 가장 크고, 고치기 쉽고 범위가 한정된다.
- **보존할 증거:** qrouter `iptables-save`(복구 시 사라짐), SG 규칙 목록과 `updated_at`, o 체인 카운터, qg tcpdump. 특히 ②는 노드에만 존재하는 변경이라 **API 감사 기록에 남지 않으므로** 스냅샷이 유일한 증거다.

**공통 질문: 사용자가 신고하기 전에 알아차리려면 무엇을 관찰했어야 하는가?**

1. **VM 안에서 시작하는 outbound 프로브, FIP 있는 VM과 없는 VM 각 1대.** 지금 프로브는 net01 → FIP(들어오는 방향)라서 이번 장애에서도 성공했을 것이다(20:19 FIP ping·SSH 정상, Grafana는 이번에 직접 확인하지 못함). 단계별(GW → 8.8.8.8)로 재면 "전부 실패 = SG", "FIP 없는 VM의 외부만 실패 = SNAT"로 바로 갈린다.
   - SLI: 1분마다 각 VM 안에서 시작한 `10.101.0.1`·`8.8.8.8` ping 성공 비율 / SLO: 7일 99.5% (6회차 제안과 동일)
2. **설정 드리프트 감시 (white-box):** 라우터마다 "API가 기대하는 NAT 규칙 수"(`enable_snat=true`면 GW SNAT 줄 존재, FIP 수만큼 float-snat 줄)와 네임스페이스의 실제 규칙을 비교, SG의 egress 규칙 수가 0이 되면 경고. ②처럼 **API에 흔적이 없는 변경**은 이 방법이 아니면 사용자 신고 전에 잡을 수 없다.

## 6. 한 줄 회고

- 원인 하나가 모든 VM 관찰을 설명해도 끝이 아니었다 — **앞 관문을 건너뛰는 실험(라우터에서 직접 송신)과 지난 기준선 diff**가 가려진 두 번째 장애를 보여 줬다.
