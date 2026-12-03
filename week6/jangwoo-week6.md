# 6회차 장애 분석 — 규칙은 열려 있는데요 (증상 B)

> 작성자: `<본인이름>` · 슬롯: `test` (리허설) · 측정: 2026-11-30 13:28–13:46
> 근거 로그: ops01 `~/faults/test/w6-1130-1328.log` · 지문 `~/faults/test/fp-*.txt` · 삭제 전 규칙 `~/faults/test/w6-egress.json`
> 표기: **실측** = 로그로 확인한 것 · **추정** = 로그로 확인하지 않은 것

## 1. 한눈에

| 항목 | 내용 |
| --- | --- |
| 실패 범위 | **VM이 시작하는 새 연결 전부** (vm1~vm3 모두, 게이트웨이·옆 VM·인터넷 모두). 들어오는 ping·SSH와 그 응답은 정상 |
| 마지막으로 보인 장치 | `tap717baa6a-81` (vm1, cmp01) — echo request 3개 |
| 처음 안 보인 장치 | `qvb717baa6a-81` (cmp01) — 0개 |
| 운명이 정해진 줄 | `neutron-openvswi-o717baa6a-8` **7번 줄** `-j neutron-openvswi-sg-fallback` → `DROP` (ping 3회에 pkts 33→36) |
| 어긋난 줄 | **빠진 줄:** API의 egress 규칙 2개(IPv4·IPv6)와, 그에 대응하는 o 체인의 `-j RETURN` 1줄. API와 노드는 서로 일치하고, 둘 다 "새 그룹의 기본 규칙"에서 빠져 있음 |
| 원인 한 줄 | 시큐리티 그룹의 egress 규칙이 전부 지워져, VM이 시작한 새 연결이 o 체인에서 허용 줄을 못 만나고 fallback DROP으로 끝난다 |

## 2. 사용자 증상

- **본인 증상: B** — VM에 SSH로 들어가는 건 되는데, VM 안에서 밖으로 나가는 게 안 됩니다. `vm1`~`vm3`이 전부 그렇습니다.
- 슬롯 배치 (실측)

| VM | fixed IP | FIP | 노드 | 포트 ID | 장치(11자) | 체인(10자) |
| --- | --- | --- | --- | --- | --- | --- |
| vm1 | 10.99.0.117 | 203.0.113.245 | cmp01 | `717baa6a-8173-4545-880c-30bdf9f4383b` | `717baa6a-81` | `717baa6a-8` |
| vm2 | 10.99.0.248 | 203.0.113.220 | cmp02 | `af37a45a-c6f3-4bab-b469-bc7ad4c9b2ae` | `af37a45a-c6` | `af37a45a-c` |
| vm3 | 10.99.0.143 | 없음 | cmp01 | `c4a4d686-e8f4-44fb-b1e6-f7e07ac8c3af` | `c4a4d686-e8` | `c4a4d686-e` |

- 게이트웨이 `10.99.0.1` · 세 VM 모두 같은 그룹 `118d946c-…`(`test-sg`) · `port_security_enabled = True`

---

## 3. 기초 다지기

### 시큐리티 그룹 (Security Group)

포트 하나에 붙는 **허용 목록**입니다. 규칙은 "이런 통신은 통과시킨다"만 쓸 수 있고, 목록에 없는 통신은 전부 버려집니다(기본 거부). 규칙마다 다음 정보가 들어갑니다.

- **방향(Direction):** `ingress`는 VM으로 들어오는 통신, `egress`는 VM에서 나가는 통신입니다.
- **Ethertype:** `IPv4` 또는 `IPv6`입니다. 둘은 서로 다른 규칙으로 따로 관리됩니다.
- **프로토콜·포트·상대 범위:** 예) `tcp 22:22 0.0.0.0/0` = 어디서든 22번으로 들어오는 TCP.

시큐리티 그룹은 **VM 단위가 아니라 포트 단위**로 적용됩니다. 같은 그룹을 쓰는 VM이 여러 대여도 실제 규칙은 포트마다 따로 만들어집니다.

### 상태 추적 (conntrack, stateful)

리눅스 커널은 지나가는 연결을 기억합니다(conntrack). 그래서 패킷마다 상태가 붙습니다.

| 상태 | 뜻 |
| --- | --- |
| NEW | 처음 보는 연결의 첫 패킷 (TCP SYN, 첫 ICMP echo) |
| ESTABLISHED | 이미 허용된 연결에 속한 패킷 (응답, 이어지는 데이터) |
| RELATED | 기존 연결과 관련된 새 패킷 (예: ICMP 오류) |
| INVALID | 상태표에 없는데 연결 중간처럼 보이는 패킷 |

시큐리티 그룹이 stateful이라는 말은 **새 연결만 규칙으로 판단하고, 그 응답은 규칙 없이 통과시킨다**는 뜻입니다. ingress 규칙만 있어도 들어온 연결의 응답은 나갈 수 있고, egress 규칙만 있어도 나간 연결의 응답은 들어올 수 있습니다.

### iptables의 구조

- **테이블:** 용도별 묶음입니다. 시큐리티 그룹은 `filter` 테이블을 씁니다.
- **체인:** 규칙을 순서대로 늘어놓은 목록입니다. 기본 체인(`FORWARD` 등)에서 사용자 체인으로 점프할 수 있습니다.
- **규칙 = 조건 + 타깃:** 패킷이 조건에 맞으면 타깃이 실행됩니다.
  - `DROP`: 조용히 버림
  - `ACCEPT`: 통과 확정
  - `RETURN`: 이 체인을 빠져나가 **나를 부른 체인의 다음 줄**로 돌아감
  - `-j <체인>`: 다른 체인으로 점프
- **위에서부터 처음 맞는 줄이 운명을 정합니다.** 같은 패킷에 대해 아래에 허용 줄이 있어도 위의 DROP에 먼저 걸리면 끝입니다.
- **카운터:** 줄마다 `pkts`·`bytes`가 쌓입니다. 테스트 전후로 늘어난 줄이 그 패킷을 처리한 줄입니다.

### VM 옆의 장치들 (OVS 하이브리드 방화벽)

```text
VM ─ tap ─[qbr (리눅스 브리지)]─ qvb ═veth═ qvo ─ br-int (OVS)
          └── 여기서 iptables가 걸린다 ──┘
```

- **tap:** VM의 가상 NIC가 호스트 쪽에 보이는 끝입니다.
- **qbr:** VM마다 하나씩 있는 리눅스 브리지입니다. 멤버는 `tap`과 `qvb` 두 개입니다.
- **qvb / qvo:** 한 쌍의 veth입니다. 한쪽(`qvb`)은 qbr에, 다른 쪽(`qvo`)은 OVS `br-int`에 꽂혀 있습니다.
- **왜 브리지를 하나 더 두나:** iptables는 OVS 포트에 붙은 tap에 직접 걸 수 없습니다. 그래서 tap을 리눅스 브리지에 꽂고, 그 브리지를 veth로 br-int에 연결합니다.
- **`net.bridge.bridge-nf-call-iptables = 1`:** 브리지를 건너는(라우팅이 아니라 L2로 전달되는) 패킷도 iptables `FORWARD` 체인을 지나가게 하는 커널 설정입니다. 이게 1이어야 qbr 안에서 필터링이 됩니다.
- **physdev 매치:** 브리지 멤버 포트로 패킷을 고르는 조건입니다. `--physdev-out tapX`는 "브리지가 tapX로 내보내려는 패킷"(= VM으로 **들어가는** 패킷), `--physdev-in tapX`는 "tapX에서 브리지로 들어온 패킷"(= VM에서 **나오는** 패킷)입니다.
- **장치 이름:** 포트 ID 앞 11자를 붙입니다(`tap717baa6a-81`). 체인 이름에는 앞 10자가 들어갑니다(`neutron-openvswi-i717baa6a-8`).

### Neutron이 만드는 체인

| 체인 | 역할 |
| --- | --- |
| `neutron-openvswi-sg-chain` | 방향을 보고 VM별 체인으로 나눠 보냄 |
| `neutron-openvswi-i<10자>` | VM으로 **들어가는** 패킷 (ingress 규칙) |
| `neutron-openvswi-o<10자>` | VM에서 **나오는** 패킷 (egress 규칙) |
| `neutron-openvswi-s<10자>` | 나오는 패킷의 출발지 IP·MAC 위조 검사 |
| `neutron-openvswi-sg-fallback` | 어떤 규칙에도 안 맞은 패킷을 버림 (`DROP`) |

i·o 체인 안에는 **API 규칙에서 나온 줄**과 **Neutron이 항상 넣는 줄**(ESTABLISHED 통과, DHCP 허용·위조 방지, INVALID 버림, fallback 점프)이 섞여 있습니다. 그래서 정상 구성에도 `DROP`이 있습니다.

### 원하는 상태와 실제 상태

- **API(DB):** `openstack security group rule list`가 보여 주는 것. 운영자가 원하는 상태입니다.
- **노드:** compute 노드의 iptables. 실제로 패킷을 거르는 상태입니다.
- **번역자:** compute 노드의 OVS 에이전트가 API 규칙을 iptables 줄로 바꿔 깝니다. 에이전트는 규칙·포트가 바뀌었다는 알림을 받았을 때 그 포트의 체인을 **다시 씁니다.**

둘이 같다고 가정하면 안 됩니다. 노드에서 누군가 줄을 바꾸면 API는 모르고, API가 바뀌면 노드도 따라 바뀝니다.

### SLI · SLO · SLA

- **SLI (지표):** 서비스 수준을 숫자로 잰 것. 예) 성공한 요청의 비율.
- **SLO (목표):** SLI가 가져야 할 값의 범위. 예) 7일 동안 성공률 99% 이상.
- **SLA (계약):** SLO를 못 지켰을 때의 결과(보상 등)가 붙은 약속.
- **오류 예산:** `100% − SLO`. 이만큼은 실패해도 된다는 허용량입니다.

### 프로브 값 읽기

Grafana `slot-probe`(= `slot_probe_success`)의 값은 세 가지입니다. **1 = 성공(초록), 0 = 실패(빨강), −1 = 측정 불가(회색).** 회색은 "실패했다"가 아니라 "프로브가 측정 위치까지 들어가지 못해 판정을 못 했다"는 뜻입니다.

---

## 4. 책 정리

### Learning OpenStack Networking 8장 — 시큐리티 그룹과 iptables (PDF p.240–244, p.248–253)

**규칙은 무엇으로 바뀌어 어디에 깔리나 (p.240–241)**

- 시큐리티 그룹은 인스턴스가 보내고 받을 수 있는 트래픽 종류를 제한하는 규칙 묶음이고, Neutron은 이를 만들고 바꾸는 API를 제공합니다.
- 포트에 시큐리티 그룹이 적용되면 Neutron이 규칙을 **iptables 규칙으로 번역**해 그 인스턴스가 올라간 **compute 노드**에 적용합니다.
- 포트를 만들 때 따로 지정하지 않으면 기본(default) 그룹이 붙습니다. 책 기준 default 그룹은 들어오는 트래픽을 모두 막고 나가는 트래픽은 모두 허용합니다.
- 모든 인스턴스에는 규칙과 별개로 IP·DHCP·MAC 위조를 막는 표준 규칙이 함께 걸립니다.
- 비교 대상인 FWaaS는 compute가 아니라 라우터 네임스페이스에서 iptables로 경계를 지킵니다. 시큐리티 그룹을 대체하지 않고 보완합니다. (훑어보기 범위)

**iptables 기초 (p.242–243)**

- 패킷은 테이블 안의 체인을 **순서대로** 지나갑니다. 시큐리티 그룹은 `filter` 테이블을 씁니다(`raw`·`mangle`은 안 씀, `nat`은 라우터의 FIP용).
- 기본 체인 다섯 개 중 인스턴스 트래픽은 호스트를 거쳐 지나가는 패킷이라 **`FORWARD`** 를 탑니다. `PREROUTING`/`POSTROUTING`은 라우터 네임스페이스의 FIP 처리에 쓰입니다.
- 한 체인에서 다른 체인으로 점프할 수 있고, 시스템은 점프한 위치를 기억했다가 돌아옵니다.
- 규칙이 맞지 않으면 다음 규칙으로 넘어가고, 맞으면 타깃(`ACCEPT`·`DROP`·`REJECT`·`RETURN` 등)을 실행합니다. `RETURN`은 부른 체인으로 돌아가라는 뜻입니다.

**새 시큐리티 그룹에 처음부터 들어 있는 규칙 (p.244)**

- 새로 만든 시큐리티 그룹에는 **IPv4·IPv6 모든 나가는 트래픽을 허용하는 egress 규칙 2개**가 미리 들어 있고, 들어오는 트래픽은 기본적으로 허용되지 않습니다.
- → 이번 장애를 읽는 기준점: egress 규칙이 없다면 그건 "처음부터 없던 것"이 아니라 **누군가 지운 것**입니다.

**체인 따라가기 (p.248–251, 핵심)**

1. 인스턴스로 오가는 트래픽은 먼저 `FORWARD`를 지나고, `neutron-filter-top` → `…-local`(비어 있어 돌아옴)을 거친 뒤 `neutron-…-FORWARD`로 점프합니다.
2. `…-FORWARD`에서는 `physdev` 모듈로 **브리지에 꽂힌 tap**을 기준으로 패킷을 고르고, 방향과 상관없이 `…-sg-chain`으로 보냅니다.
3. `…-sg-chain`에서 방향에 따라 갈립니다. **밖에서 tap으로 들어오는** 패킷은 `…-i<포트ID>` 체인, **tap에서 나가는** 패킷은 `…-o<포트ID>` 체인입니다.
4. i 체인은 `state` 모듈로 연결 상태를 보고, DHCP 서버의 응답을 허용하며, 그룹 규칙에 해당하는 줄을 거칩니다. **어떤 줄에도 맞지 않으면 `…-sg-fallback`의 `DROP`** 으로 버려집니다.
5. o 체인은 먼저 인스턴스의 DHCP 요청을 허용하고, 나머지는 `…-s<포트ID>` 체인에서 출발지 IP·MAC이 포트에 등록된 값인지 검사합니다(위조 방지). 이어서 인스턴스가 DHCP 서버 노릇을 못 하게 막고, 상태를 확인한 뒤 egress 규칙을 거칩니다.
6. 체인을 무사히 빠져나온 패킷은 `…-sg-chain` 마지막 줄의 `ACCEPT`로 통과합니다.

- 책은 체인 이름에 포트 ID **앞 9자**가 들어간다고 쓰지만 예시(`c2a46367-1`)는 10자입니다.

**qbr이 왜 있나 (4장 PDF p.104, 보강)**

- OVS 구성에서 시큐리티 그룹을 켜면 인스턴스는 br-int에 바로 붙지 않고, br-int와 연결된 리눅스 브리지에 붙습니다. OVS 브리지 포트에 붙은 tap에는 iptables 규칙을 걸 수 없기 때문입니다.

### SRE 4장 — Service Level Objectives (PDF p.63–74)

**용어 (p.63–66)**

- **SLI**는 서비스 수준의 한 측면을 신중하게 정의한 정량 지표입니다. 지연 시간, 오류율, 처리량, 가용성(잘 만든 요청 중 성공한 비율)이 대표적입니다. 원하는 값을 직접 재기 어려우면 대리 지표를 씁니다.
- **SLO**는 SLI가 가져야 할 목표 값이나 범위입니다(`SLI ≤ 목표` 꼴). SLO를 정하고 알리면 사용자의 기대가 정해져, 근거 없는 불만도 과의존도 줄어듭니다.
- **SLA**는 SLO를 지키거나 못 지켰을 때의 결과가 들어 있는 계약입니다. "SLO를 못 지키면 무슨 일이 생기나?"에 명시적인 결과가 없으면 그건 SLO입니다.
- Chubby 사례: 너무 잘 돌아가서 다른 서비스들이 "절대 안 죽는다"고 가정하고 의존하게 됐습니다. 그래서 목표를 넘지 않도록 일부러 계획된 중단을 만들었습니다.

**지표는 사용자가 신경 쓰는 것에서 고른다 (p.66–69)**

- 모니터링에서 잴 수 있는 지표를 전부 SLI로 쓰지 말고, 사용자가 시스템에 원하는 것을 기준으로 몇 개만 고릅니다. 너무 많으면 중요한 것에 집중하지 못하고, 너무 적으면 중요한 동작을 놓칩니다.
- 서버 쪽 지표만 보면 사용자가 겪는 문제를 놓칠 수 있어서, 일부는 **클라이언트 쪽에서** 재야 합니다.
- 평균은 꼬리를 가립니다. 분포(백분위)로 봅니다.
- SLI 정의를 표준화합니다: 집계 구간, 측정 빈도, 포함하는 요청, 측정 위치 등.

**목표 정하기 (p.69–73)**

- 잴 수 있는 것이 아니라 **사용자가 신경 쓰는 것**에서 출발하고, 목표에서 거꾸로 지표를 찾는 편이 낫습니다.
- SLO는 측정 방법과 유효 조건까지 써야 명확합니다.
- **100%를 요구하지 않습니다.** 혁신·배포 속도를 떨어뜨리고 비싼 보수적 설계를 강요하기 때문입니다. 대신 **오류 예산**을 두고 일·주 단위로 추적합니다.
- 목표 고르는 요령: 현재 성능을 그대로 목표로 삼지 않기, 단순하게, 절대값("항상", "무한히") 피하기, SLO는 최소한으로, 느슨하게 시작해 조이기.
- 통제 루프: SLI 측정 → SLO와 비교 → 조치가 필요한지 판단 → 조치. SLO가 없으면 언제 움직여야 할지 모릅니다.
- 사용자에게 알리는 SLO보다 내부 SLO를 더 빡빡하게 두면 대응할 여유가 생깁니다.

---

## 5. 책 환경 vs 우리 환경

| 항목 | 책 (Havana/Icehouse, LinuxBridge 예시) | 우리 (2026.1, Kolla, OVS 하이브리드) — test 슬롯 실측 |
| --- | --- | --- |
| 체인 접두어 | `neutron-linuxbri-*` | `neutron-openvswi-*` |
| VM 옆 장치 | tap이 `brq-*` 브리지에 바로 붙음 | `tap` ─ `qbr` ─ `qvb`═`qvo` ─ `br-int` (qbr 멤버는 tap·qvb 2개) |
| 브리지 필터 설정 | (언급 없음) | `net.bridge.bridge-nf-call-iptables = 1` |
| FORWARD | `neutron-filter-top`, `neutron-linuxbri-FORWARD` | `neutron-filter-top`, `neutron-openvswi-FORWARD` (구조 같음) |
| sg-chain 분기 | physdev-out → i, physdev-in → o | 같음 (`--physdev-is-bridged`, 주석 "Jump to the VM specific chain.") |
| sg-chain 마지막 `ACCEPT` | 있음 (p.251) | 이번에는 포트 ID로 grep해서 **조회 범위 밖** — 미확인 |
| 체인 이름 길이 | 본문 9자, 예시 10자 | **10자** (`717baa6a-8`), 장치는 11자 (`tap717baa6a-81`) |
| i 체인 DHCP 줄 | DHCP 서버 IP를 출발지로 지정 (`-s 10.30.0.3/32`) | VM IP·브로드캐스트를 목적지로, `--sport 67 --dport 68` |
| i 체인 끝 | 그룹 규칙 → fallback | 그룹 규칙 → **INVALID DROP** → fallback |
| CLI | `neutron security-group-*` | `openstack security group …` |
| iptables 위치 | 호스트 | 에이전트는 `neutron_openvswitch_agent` 컨테이너에서 쓰지만 호스트·컨테이너 모두 `iptables v1.8.10 (nf_tables)` → **호스트 `sudo iptables`로 같은 체인이 보임** |
| default 그룹 | 들어오는 것 전부 거부, 나가는 것 전부 허용 | egress IPv4·IPv6 + **같은 default 그룹 멤버에게서 오는 ingress IPv4·IPv6** (remote group = 자기 자신) |
| 새 그룹의 기본 규칙 | egress IPv4·IPv6 2개 | 같음 (`<본인ID>-sg` 기준선: egress 2 + 추가한 ingress icmp·tcp22) |

---

## 6. 조사 타임라인

| 순서 | 가설 | 확인한 것 | 관찰 (실측) | 판단 |
| --- | --- | --- | --- | --- |
| 1 | 지난주 5A처럼 SNAT 문제 | VM 안에서 8.8.8.8 ping | vm1·vm2·vm3 모두 0/3 | 5A라면 FIP 있는 vm1·vm2는 나가야 함 → **SNAT만의 문제 아님** |
| 2 | 라우터 자체(5B처럼 qg down) | VM 안에서 게이트웨이 `10.99.0.1`, 옆 VM ping | 둘 다 0/3 | 라우터를 거치지 않는 옆 VM도 실패 → **라우터·NAT 가설 폐기**. 문제는 VM 바로 옆 |
| 3 | VM 자체가 죽었다 / 네트워크가 끊겼다 | 밖에서 FIP ping·SSH, qrouter에서 NS SSH | 전부 성공 | 같은 포트로 **들어오는 건 되고 나가는 것만 안 됨** → 방향에 따라 다르게 판단하는 곳 = 시큐리티 그룹 |
| 4 | 그룹의 나가는 규칙 | `rule list` Direction 열 세기 | **ingress 2, egress 0** | 신고자가 본 22·ICMP는 ingress였다. egress가 비어 있음 |
| 5 | 노드에도 그대로 반영됐나 | cmp01 `iptables -S` o 체인 | 8줄 → 7줄, `-j RETURN`(egress 허용) 줄만 없음 | API와 노드는 일치. 둘 다 기본 규칙에서 빠짐 |
| 6 | 패킷이 정말 거기서 버려지나 | tap·qvb·qvo 동시 캡처 | echo request가 **tap에만 3개**, qvb·qvo 0개 | qbr 안 iptables에서 사라짐 |
| 7 | 어느 줄인가 | VM ping 전후 o 체인 카운터 | **7번 fallback 33→36 (+3)** | 운명이 정해진 줄 확정 |

## 7. 증상 표 (①, 실측)

| 시험 | 기준선 13:32 | 6B 13:40 | 복구 후 13:44 |
| --- | --- | --- | --- |
| vm1 FIP ping / FIP SSH / NS SSH | 3 / OK / OK | **3 / OK / OK** | 3 / OK / OK |
| vm2 FIP ping / FIP SSH / NS SSH | 3 / OK / OK | **3 / OK / OK** | 3 / OK / OK |
| vm3 NS SSH | OK | **OK** | OK |
| vm1 → GW · 옆 VM · 8.8.8.8 | 3 · 3 · 3 | **0 · 0 · 0** | 3 · 3 · 3 |
| vm2 → GW · 옆 VM · 8.8.8.8 | 3 · 3 · 3 | **0 · 0 · 0** | 3 · 3 · 3 |
| vm3 → GW · 옆 VM · 8.8.8.8 | 3 · 3 · 3 | **0 · 0 · 0** | 3 · 3 · 3 |

실패 범위: **들어오는 방향은 전부 정상, VM이 시작하는 통신은 목적지와 관계없이 전부 실패.**

## 8. 장치별 관찰 (④⑤, vm1 · cmp01, 실측)

| 장치 | vm1 → `10.99.0.1` echo request | vm1 → `8.8.8.8` echo request | 해석 |
| --- | --- | --- | --- |
| `tap717baa6a-81` | **3개** | **3개** | VM이 보낸 패킷이 호스트에 나옴 — **마지막으로 보인 곳** |
| `qvb717baa6a-81` | 0개 | 0개 | qbr가 qvb로 넘기지 않음 — **처음 안 보인 곳** |
| `qvo717baa6a-81` | 0개 | 0개 | br-int까지 못 감 |

들어오는 SSH(대조): 같은 시각 `capin vm1`에서 SYN → SYN-ACK → ACK → 배너가 tap·qvb·qvo 모두에 보였습니다. **같은 장치, 같은 브리지에서 방향에 따라 결과가 갈립니다.**

qbr 구성: 멤버 `qvb717baa6a-81`, `tap717baa6a-81` · `net.bridge.bridge-nf-call-iptables = 1`

## 9. 체인 따라가기 (⑥⑦, 책 p.249–251 순서)

vm1이 **보낸** echo request가 tap에서 qbr로 들어와 qvb 쪽으로 넘어가려는 순간:

```text
FORWARD
 ├─ -j neutron-filter-top                        → (local 비어 있음) 돌아옴
 └─ -j neutron-openvswi-FORWARD                  → physdev 규칙으로 sg-chain  (이 체인 내용은 조회 안 함, 책 기준)
     neutron-openvswi-sg-chain
      └─ --physdev-in tap717baa6a-81 --physdev-is-bridged -j neutron-openvswi-o717baa6a-8
          neutron-openvswi-o717baa6a-8   (6B: 7줄)
           1  -s 0.0.0.0/32 -d 255.255.255.255/32 udp 68→67 -j RETURN   (DHCP Discover)
           2  -j neutron-openvswi-s717baa6a-8     → 출발지 10.99.0.117 + MAC fa:16:3e:b4:a1:46 맞음 → RETURN
           3  udp 68→67 -j RETURN                                       (DHCP Request)
           4  udp 67→68 -j DROP                                         (VM이 DHCP 서버 노릇 금지)
           5  state RELATED,ESTABLISHED -j RETURN                       ← 들어온 SSH의 응답은 여기서 통과
           ·  (기준선의 6번 `-j RETURN` = egress 허용 줄이 없음)        ← 원래 새 연결이 통과하던 곳
           6  state INVALID -j DROP
           7  -j neutron-openvswi-sg-fallback  →  DROP                  ★ 여기서 끝 (ping 3회 → +3)
```

카운터 (테스트 전후 diff, 실측):

| 시험 | 늘어난 줄 | 해석 |
| --- | --- | --- |
| vm1 안에서 GW ping 3회 | 2번 s 체인 +24 · 5번 ESTABLISHED +21 · **7번 fallback 33 → 36 (+3)** | echo 3개가 위조 검사는 통과하고, NEW라 5번에 안 맞고, 허용 줄이 없어 fallback으로 감. 2·5번 증가분은 같이 오간 SSH 세션(측정용) 패킷 |
| 밖에서 vm1로 NS SSH 1회 | 2번 +17 · 5번 ESTABLISHED +17 · **7번 변화 없음** | 들어온 연결의 응답은 전부 ESTABLISHED로 나감 |

- 2분 뒤(13:44:26)에도 o 체인에 `-j RETURN` 줄이 없었습니다. API 상태가 그대로이니 에이전트도 그대로 둡니다.

## 10. API ↔ 노드 규칙 짝짓기 (⑧)

| API 규칙 (`test-sg`) | 기준선 노드 줄 (vm1) | 6B API | 6B 노드 | 짝 |
| --- | --- | --- | --- | --- |
| ingress icmp IPv4 0.0.0.0/0 | i `-p icmp -j RETURN` | 있음 | 있음 | ✅ |
| ingress tcp 22:22 IPv4 0.0.0.0/0 | i `-p tcp --dport 22 -j RETURN` | 있음 | 있음 | ✅ |
| **egress any IPv4 0.0.0.0/0** | **o 6번 `-j RETURN`** | **없음** | **없음** | ❌ **빠진 줄** |
| **egress any IPv6 ::/0** | ip6tables 쪽 (미조회) | **없음** | 미조회 | ❌ **빠진 줄** (API 기준) |
| (Neutron 기본) | i 1·2·3·6·7번, o 1~5·7·8번, s 체인 | — | 그대로 | 규칙과 무관한 표준 줄 |

- 6A와 달리 **API와 노드는 서로 맞습니다.** 에이전트는 API를 충실히 번역했고, 번역할 egress 규칙이 없었을 뿐입니다.
- 어긋남의 기준은 "새 시큐리티 그룹에는 egress IPv4·IPv6 2개가 처음부터 들어 있다"(책 p.244)입니다. 지금은 `ingress=2 egress=0`, 그룹 revision 5 → 7(규칙 2개 삭제)입니다.
- 신고자의 "22번도 ICMP도 열려 있다"는 맞는 말이지만 **Direction 열을 안 본 것**입니다. 둘 다 ingress 규칙이었습니다.

## 11. 최종 원인과 근거

**원인:** `test-sg`의 egress 규칙 2개(IPv4·IPv6)가 삭제됐다. 에이전트가 이를 반영해 세 VM 포트의 o 체인에서 egress 허용 줄(`-j RETURN`)을 뺐다. 그래서 VM이 시작하는 새 연결은 o 체인의 어떤 허용 줄에도 맞지 않고 `sg-fallback`의 DROP으로 끝난다.

**되는 것이 왜 되는가**

| 되는 것 | 이유 |
| --- | --- |
| 밖에서 VM으로 ping·SSH | 들어오는 패킷은 i 체인을 타고, ingress 규칙(icmp·tcp22)은 그대로입니다. |
| 그 응답이 밖으로 나감 | 시큐리티 그룹은 stateful입니다. 응답은 o 체인 5번 `RELATED,ESTABLISHED RETURN`에서 egress 규칙 없이 통과합니다 (SSH 때 fallback 카운터 변화 없음). |
| Grafana FIP 프로브·Horizon 정상 | FIP 프로브는 전부 밖에서 시작하는 연결입니다. Horizon은 VM·네트워크 상태만 보여 줍니다. |
| DHCP 갱신 (추정) | o 체인 1·3번 DHCP 허용 줄은 egress 규칙과 별개인 Neutron 표준 줄이라 남아 있습니다. |

**책과 연결:** 새 그룹은 egress 2개를 기본으로 갖고(p.244), 규칙은 compute 노드의 iptables로 번역됩니다(p.241). o 체인은 `physdev-in tap`으로 들어가는 VM별 체인이며 마지막에 fallback DROP이 있습니다(p.249–251). 허용 줄이 사라지면 fallback이 결정합니다.

## 12. 지난주(라우터·NAT) 가설과 구별한 관찰

| 관찰 | 5회차라면 | 이번 |
| --- | --- | --- |
| 실패한 VM | 5A: FIP 없는 vm3만 · 5C: vm2만 | **vm1~vm3 전부** |
| 같은 서브넷 게이트웨이·옆 VM ping | 성공 (라우터 안쪽 문제라 내부 통신은 정상) | **실패** |
| 들어오는 FIP ping·SSH | 5B·5C는 실패 | **성공** |
| 패킷이 멈춘 위치 | net01 qrouter (qr 수신까지는 정상) | **compute의 qbr 안** — tap에서 qvb로 못 넘어감, net01까지 가지도 않음 |
| 라우터 상태 | SNAT 줄·qg·기본 경로가 바뀜 | 지문 `[router] SNAT=2, default=1` 그대로 |

## 13. SRE

**이번에 반응한 기존 프로브 (cc01·cc03 실측, `slot_probe_success`)**

| 프로브 | 값 | 의미 |
| --- | --- | --- |
| `5_ew_same_node` vm1→vm3, `6_ew_cross_node` vm1→vm2, `7_ew_reverse` vm2→vm1 | **0 (빨강)** | VM이 시작하는 내부 통신 |
| `8_metadata` vm1·vm2 → 169.254.169.254 | **0 (빨강)** | VM이 시작하는 HTTP |
| `1_fip_icmp`, `2_fip_ssh`, `3_fip_mtu`, `4_qrouter` | 1 | 전부 밖에서 시작하는 연결 |
| `9_ssh_bulk` vm → ops01 | 1 | 이름은 vm 출발이지만, 밖에서 SSH로 들어가 데이터를 받아 오는 방식이라 응답이 ESTABLISHED로 나가는 것으로 **추정** |

FIP 프로브만 봤다면 초록이었을 장애입니다. **VM 안에서 시작하는 프로브(5~8)가 있어서 잡혔습니다.**

**SLI (한 문장):** 슬롯의 각 VM 안에서 1분마다 **새 연결로** 게이트웨이와 옆 VM에 ping 1회를 보내 응답을 받으면 성공으로 세고, 7일 동안의 성공 비율을 VM별로 낸다. (VM에 들어가지 못한 회차는 실패가 아니라 "측정 불가"로 따로 센다.)

- 사용자가 겪은 건 "VM 안에서 밖으로 못 나간다"입니다. 이건 **VM 안(클라이언트 쪽)에서** 재야 보입니다. 밖에서 VM을 찌르는 프로브는 응답이 conntrack으로 나가서 계속 초록입니다(책 p.67: 서버 쪽 지표만으로는 사용자 문제를 놓친다).
- 8.8.8.8은 SLI에서 뺐습니다. 외부 인터넷 상태가 섞이면 우리 클러스터의 수준을 재는 지표가 흐려집니다. 대신 정보용 프로브로 따로 둡니다(책 p.69: 단순하게).
- 회색을 따로 세는 이유: VM 안 프로브는 SSH로 들어가는 데 의존합니다. 들어가지 못한 것(6A 같은 장애)과 나가지 못한 것(이번)을 같은 실패로 세면 원인이 섞입니다.

**SLO: 99% (7일)**

- 10,080회 중 약 100회(≈1시간 40분)까지 실패를 허용합니다.
- 7일과 99%인 이유는 6A와 같습니다. 스터디가 주 단위로 돌고, 월요일 복구·재주입 같은 계획 작업에도 잠깐씩 실패가 나니 100%로 두면 알람이 의미를 잃습니다(책 p.70).
- 이번 장애는 세 VM 모두 1주 내내 0이라 오류 예산을 몇 시간 만에 다 씁니다.

**화이트박스 보완:** 그룹별 `egress` 규칙 수를 세는 점검(이번 `fp`의 `[API] egress=` 줄)을 하루 한 번 돌리면, 0이 되는 순간 원인까지 바로 나옵니다.

## 14. 복구 제안 (실행하지 않음)

| 방법 | 영향 범위 | 비고 |
| --- | --- | --- |
| **egress 규칙 2개 다시 만들기** — `openstack security group rule create --egress --ethertype IPv4 <본인ID>-sg`, 같은 명령을 `IPv6`로 한 번 더 | 그 그룹을 쓰는 포트 전부(= 원래 의도한 상태로) | 리허설에서 검증: 10초 안에 o 체인에 `-j RETURN`이 돌아오고 matrix 정상, 지문이 기준선과 같음. 규칙 ID는 새로 생김 |
| 에이전트 재시작 | 노드 전체 | **효과 없음으로 추정.** 에이전트는 API를 그대로 다시 번역할 뿐이고, API에 egress가 없음 |

- 6A와 반대입니다. 6A는 노드가 API와 달라서 노드를 고쳐야 하고, 6B는 **API 자체가 바뀌어서** API를 고쳐야 합니다.
- IPv6 규칙도 같이 되돌려야 원래 상태와 같아집니다. 학생 6B 슬롯(cc01·cc03)도 두 개가 모두 빠져 있었습니다.

## 15. 헛짚은 부분

| 잘못 세운 가설 | 왜 그렇게 생각했나 | 버리게 만든 관찰 |
| --- | --- | --- |
| 5A처럼 SNAT 규칙이 없다 | "밖으로 나가는 게 안 된다" | FIP 있는 vm1·vm2도 실패, 게이트웨이 ping도 실패 |
| 라우터가 죽었다 (5B) | 슬롯 VM 전부 실패 | 라우터를 안 거치는 옆 VM ping도 실패, 들어오는 FIP는 정상, 라우터 지문 그대로 |
| 시큐리티 그룹은 아니다 | 신고자가 "22·ICMP 열려 있다"고 확인함 | Direction 열을 세 보니 egress가 0 |

## 16. 미검증

- `neutron-openvswi-FORWARD` 체인 내용, sg-chain 마지막 `ACCEPT` 줄 (grep 범위 밖)
- ip6tables에서 IPv6 egress 줄이 빠졌는지
- 주입 전에 VM이 맺어 둔 나가는 연결이 계속 유지되는지 — ESTABLISHED 줄이 남아 있어 유지될 것으로 **추정**
- DHCP 갱신·새 VM의 메타데이터(키 주입) 영향 — DHCP는 정상, 메타데이터는 실패로 **추정** (`8_metadata` 프로브 0)
- 측정 함수 표시 문제: VM 안 ping이 0 received일 때도 `nsrun`이 "(VM 진입 실패)"를 같이 찍음. 실제로는 진입 성공 (카운터·ping 출력으로 확인)