---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH06-6
keywords: NoSQL, MongoDB, Redis, CAP theorem, BASE, document, key-value, column, graph
---

# NoSQL (★★)

#cs #database #nosql #redis #mongodb #cap

## Overview Table

| NoSQL 종류 | 대표 DB | 사용 사례 |
|-----------|--------|---------|
| 키-값(Key-Value) | Redis, DynamoDB | 캐시, 세션, 장바구니 |
| 도큐먼트 | MongoDB, CouchDB | 상품 카탈로그, CMS |
| 컬럼형(Wide Column) | Cassandra, HBase | 시계열, 로그, 분석 |
| 그래프 | Neo4j | SNS 관계, 추천 |

## NoSQL이란?

- **Not Only SQL** — 관계형 DB가 아닌 DB의 총칭
- 스키마 유연성, 수평 확장, 대규모 분산 처리에 강점
- ACID보다 **BASE** 성질 적용

### RDBMS vs NoSQL

| | RDBMS | NoSQL |
|-|-------|-------|
| 스키마 | **고정 스키마** | **유연한 스키마** (schemaless) |
| 확장 | 수직 확장 | **수평 확장** |
| 관계 | 조인으로 표현 | 비정규화/임베딩 |
| 트랜잭션 | **강한 ACID** | BASE (최종 일관성) |
| 쿼리 | 표준 SQL | DB별 고유 API |
| 적합 | 복잡한 관계, 금융 | 대용량, 빠른 개발, 비정형 |

## CAP 정리 (CAP Theorem)

분산 시스템에서 아래 3가지를 **동시에 모두 만족할 수 없음**:

```
        C (일관성)
       / \
      /   \
CA  /     \ CP
   /       \
  /    AP   \
A ─────────── P
(가용성)    (분단 허용)
```

| 성질 | 설명 |
|------|------|
| **C (Consistency)** | 모든 노드가 동일한 최신 데이터를 봄 |
| **A (Availability)** | 모든 요청에 응답 (오류 제외) |
| **P (Partition Tolerance)** | 네트워크 분단 발생 시에도 동작 |

> [!important] P는 선택이 아님
> 분산 시스템에서 네트워크 분단은 피할 수 없으므로 **P는 항상 만족**해야 함.
> 따라서 실질적 선택은 **CP(일관성 우선)** vs **AP(가용성 우선)**.

- **CP**: MongoDB, HBase, Zookeeper — 분단 시 일부 서비스 중단, 데이터 일관성 유지
- **AP**: Cassandra, DynamoDB, CouchDB — 분단 시에도 서비스, 데이터 일시 불일치 허용

## BASE

NoSQL의 일관성 모델:

| | ACID | BASE |
|-|------|------|
| **BA** | Atomic | **B**asically **A**vailable: 기본적으로 가용 |
| **S** | Consistent | **S**oft state: 항상 일관되지 않아도 됨 |
| **E** | Isolated/Durable | **E**ventually consistent: 결국엔 일관성 도달 |

## 키-값 저장소 — Redis

- **In-Memory** 데이터 구조 저장소
- 초당 수십만 건 처리 가능 → **캐시, 세션, 순위표**에 적합

### Redis 데이터 타입

| 타입 | 명령 | 사용 예 |
|------|------|--------|
| **String** | GET/SET | 캐시, 카운터 |
| **List** | LPUSH/RPOP | 큐, 최근 방문 기록 |
| **Set** | SADD/SMEMBERS | 태그, 좋아요 목록 |
| **Sorted Set** | ZADD/ZRANGE | **실시간 순위표** |
| **Hash** | HSET/HGET | 사용자 프로필 필드별 저장 |

### Redis 영속성

- **RDB**: 주기적 스냅샷 → 빠른 복구, 일부 데이터 손실 가능
- **AOF**: 모든 쓰기 명령 로그 → 안전하지만 느림
- **혼합(Hybrid)**: RDB + AOF 함께 사용

## 도큐먼트 저장소 — MongoDB

- **JSON 유사 BSON** 형식으로 도큐먼트 저장
- 스키마 없이 유연한 데이터 구조

```json
{
  "_id": "ObjectId('...')",
  "name": "iPhone 15",
  "price": 1200000,
  "specs": {
    "storage": "256GB",
    "color": ["블랙", "화이트", "블루"]
  },
  "reviews": [
    {"user": "kim", "rating": 5, "comment": "좋아요"}
  ]
}
```

### MongoDB vs RDBMS 용어

| MongoDB | RDBMS |
|---------|-------|
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |
| `_id` | Primary Key |

### 임베딩 vs 참조

```
임베딩(Embedding): 관련 데이터를 같은 도큐먼트에 포함
→ 조회 빠름, 중복 발생 가능

참조(Reference): 다른 컬렉션 _id 저장 (RDBMS FK 유사)
→ 정규화, 조회 시 추가 쿼리 필요 ($lookup)
```

## 컬럼형 — Cassandra

- **대용량 쓰기** 최적화, 시계열 데이터
- **AP** 시스템 (가용성 + 분단 허용)
- 선형 확장 (노드 추가로 성능 선형 증가)
- 사용: IoT 센서 데이터, 로그, 이벤트 스트리밍

## NoSQL 선택 기준

```
캐시/세션/순위 → Redis
유연한 도큐먼트, 빠른 개발 → MongoDB
대용량 쓰기, 시계열 → Cassandra
관계 기반 쿼리 → Neo4j (그래프)
관계형 + 수평 확장 → CockroachDB, Spanner (NewSQL)
```

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| CAP에서 동시에 못 만족 | C, A, P 중 **2가지만** 가능 |
| 분산 시스템에서 P | P는 **항상 필수** → CP vs AP 선택 |
| Redis 순위표 | **Sorted Set (ZADD)** |
| MongoDB 도큐먼트 형식 | **BSON** (JSON 유사) |
| BASE의 E | **Eventually Consistent** (최종 일관성) |
| NoSQL vs RDBMS 확장 | NoSQL=**수평 확장**, RDBMS=수직 확장 |
| Cassandra 특징 | **대용량 쓰기**, AP 시스템 |

## Related Notes
- [[01-데이터베이스-개요]]
- [[05-DB설계-정규화]]
- [[../04-네트워크/07-프록시와-로드밸런싱]]
