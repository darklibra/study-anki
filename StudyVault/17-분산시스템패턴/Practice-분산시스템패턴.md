---
tags:
  - distributed-systems
  - practice
source_pdf: source/Patterns of Distributed Systems.pdf
part: Part 1-6
keywords: practice, distributed systems, patterns, interview
---

# 분산 시스템 패턴 Practice (10 questions)

#practice #distributed-systems

## Related Concepts
- [[01-분산시스템-약속과-위험]]
- [[02-단일서버-견고성과-패턴사고]]
- [[03-로그와-리더기초패턴]]
- [[04-정족수와-세대시계]]
- [[05-합의와-복제로그]]
- [[06-멱등과-버전일관성]]
- [[07-파티션과-트랜잭션패턴]]
- [[08-분산시간-패턴]]
- [[09-클러스터-멤버십-관리]]
- [[10-노드-간-통신-패턴]]

> [!hint]- 핵심 패턴 요약
> | 키워드 | 핵심 암기 포인트 |
> |---------|-------------------|
> | WAL | 로그 → fsync → 페이지, 재생 가능 |
> | Quorum | N=2f+1, R+W>N |
> | HLC | 물리+논리 시계 결합 |
> | Lease | TTL + 시계 스큐 여유 |
> | Batched Request | 처리량↑, 지연↑ trade-off |

---

## Question 1 - 큐잉 폭발 판단 [recall]
> 요청 크기가 4KB이고 1Gbps 링크를 쓰는 단일 서버가 초당 몇 건 처리 가능한지 계산해 보라.

> [!answer]- 정답 보기
> 1Gbps ≈ 125MB/s, 4KB 요청이므로 125MB / 4KB ≈ 32k req/s. 이를 넘으면 큐잉이 즉시 증가한다.

---

## Question 2 - 리더 교체 안전 조건 [recall]
> 새 리더가 쓰기를 시작하기 전에 반드시 확인해야 하는 두 가지 조건은?

> [!answer]- 정답 보기
> (1) 자신이 세대 시계 상 최신 term을 가진 후보임을 과반수에게서 인정받고, (2) 하이 워터마크를 갱신해 커밋 가능한 로그 경계를 확보해야 한다.

---

## Question 3 - 파티션 로그 삭제 기준 [recall]
> 로우 워터마크가 필요한 이유와 계산 방법을 설명하라.

> [!answer]- 정답 보기
> 모든 replica가 적용한 최소 offset을 알아야 해당 구간을 안전하게 스냅샷/삭제할 수 있다. 리더는 팔로워별 ack offset을 추적하고 가장 작은 값을 로우 워터마크로 발표한다.

---

## Question 4 - 멱등과 재시도 [application]
> 결제 API가 최소 한 번 전달 네트워크 위에 있을 때, 재시도 전략을 멱등 수신 패턴으로 설계하는 방법을 제시하라.

> [!answer]- 정답 보기
> 클라이언트는 `paymentId`와 nonce를 요청에 포함하고, 서버는 해당 ID를 로그/캐시에 저장해 이미 처리된 요청이면 같은 영수증을 반환한다. TTL은 결제 정산 기간과 동일하게 두어 재사용을 방지한다.

---

## Question 5 - 팔로워 읽기 지연 한계 [application]
> 서울과 런던에 replica가 있을 때, 팔로워 읽기를 허용하면서 고객이 자신이 쓴 값을 바로 읽게 하려면 어떤 메타데이터를 동봉해야 하는가?

> [!answer]- 정답 보기
> 클라이언트가 마지막 쓰기의 로그 offset 또는 하이 워터마크를 함께 보내고, 팔로워는 자신이 해당 offset 이상인지 확인 후 응답한다. 아니면 리더로 재라우팅한다.

---

## Question 6 - Range 파티션 핫스팟 [analysis]
> 키 범위 파티션에서 특정 범위에 액세스가 몰릴 때 발생하는 현상과 이를 완화할 수 있는 설계 옵션을 평가하라.

> [!answer]- 정답 보기
> 단일 파티션이 디스크/CPU 병목이 되어 지연이 폭발한다. 해결책은 자동 스플릿(중간 키로 범위 분할), 핫 키 캐시, 또는 임시 해시 파티션(dual key)을 도입하는 것이다. 각 방법은 메타데이터 복잡도 증가라는 trade-off를 갖는다.

---

## Question 7 - HLC와 TrueTime 비교 [analysis]
> 램포트 시계·HLC·TrueTime을 비교하여 어떤 면에서 HLC가 합리적 선택이 되는지 논하라.

> [!answer]- 정답 보기
> 램포트는 논리 순서만 제공해 물리 지연을 모른다. TrueTime은 물리 시계 + 원자/ GPS 하드웨어로 ε bounds를 측정하지만 비용이 크다. HLC는 소프트웨어적으로 물리 시계 + 논리 카운터를 결합해 bounded staleness를 제공하므로 하드웨어 의존 없이 Spanner 유사 모델을 일부 구현할 수 있다.

---

## Question 8 - 리스 만료 시나리오 [recall]
> 리더가 리스를 잃는 대표적인 원인 2가지를 쓰고, 각각의 안전 장치를 설명하라.

> [!answer]- 정답 보기
> (1) GC pause/네트워크 단절로 갱신 실패: 세대 시계가 커지면 자동 step-down. (2) 실제 장애: TTL이 끝나면 다른 노드가 리스를 획득하고, 이전 리더의 쓰기는 term mismatch로 거부된다.

---

## Question 9 - 단일 소켓 채널 장단점 [recall]
> 단일 소켓 채널 패턴을 사용할 때 얻는 이점과 주의할 점을 나열하라.

> [!answer]- 정답 보기
> 장점: 커넥션 수 감소, TLS handshake amortization, 커널 리소스 절약. 주의: HOL blocking 가능, 프레이밍/flow control을 직접 구현해야 한다.

---

## Question 10 - 2PC vs Saga [application]
> 재고 파티션과 결제 파티션을 동시에 갱신해야 한다. 2PC와 Saga 중 무엇을 선택할지 판단 근거를 제시하라.

> [!answer]- 정답 보기
> 강한 일관성이 필수이고 두 파티션이 동일 클러스터에 있다면 2PC로 즉시 일관성을 보장할 수 있다. 하지만 coordinator 장애나 장기 잠금이 우려되거나 외부 서비스가 포함되면 보상 트랜잭션을 정의한 Saga가 더 현실적이다. MIT 면접에서는 각 패턴의 고가용성 trade-off를 명시하는 것이 핵심.

---

> [!summary]- 패턴 요약
> | 포인트 | 기억법 |
> |---------|--------|
> | 리소스 한계 | 가장 작은 자원이 전체 처리량 결정 |
> | 합의 | 과반수 + 세대 시계 |
> | 일관성 | HWM/로우 워터마크로 범위 제한 |
> | 시간 | HLC + Clock-bound wait |
> | 운영 | Consistency core + gossip + 단일 채널 |
