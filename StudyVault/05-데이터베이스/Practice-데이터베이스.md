---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH06
keywords: practice, database, SQL, index, transaction, normalization, NoSQL
---

# 데이터베이스 Practice (15 questions)

#practice #database

## Related Concepts
- [[01-데이터베이스-개요]]
- [[02-RDBMS기본]]
- [[03-SQL]]
- [[04-효율적쿼리]]
- [[05-DB설계-정규화]]
- [[06-NoSQL]]

> [!hint]- 핵심 패턴 (클릭하여 보기)
> | Keyword | Answer |
> |---------|--------|
> | ACID | 원자·일관·격리·지속 |
> | 인덱스 자료구조 | B+ 트리 |
> | Dirty Read 방지 | READ COMMITTED |
> | 정규화 목적 | 이상 제거, 중복 최소화 |
> | CAP | 3가지 중 2가지만 |

---

## Question 1 - 트랜잭션 ACID [recall]
> ACID 4가지 성질을 설명하고, 각각이 보장하는 것을 예시와 함께 설명하세요.

> [!answer]- 정답 보기
> - **A(Atomicity, 원자성)**: All or Nothing. 은행 이체에서 출금+입금이 모두 성공하거나 모두 실패
> - **C(Consistency, 일관성)**: 트랜잭션 전후 DB 제약 조건 만족. 이체 전후 잔액 합 동일
> - **I(Isolation, 격리성)**: 동시 실행 트랜잭션이 서로 영향 없음. 내 트랜잭션 중간 결과를 다른 트랜잭션이 못 봄
> - **D(Durability, 지속성)**: 커밋 후 영구 저장. 장애가 나도 커밋된 데이터는 유지 (WAL 로그)

---

## Question 2 - 격리 수준 [analysis]
> Dirty Read, Non-Repeatable Read, Phantom Read의 차이를 예시로 설명하세요.

> [!answer]- 정답 보기
> - **Dirty Read**: T1이 UPDATE 후 미커밋 상태. T2가 그 값을 읽음. T1이 ROLLBACK → T2는 없던 값을 읽은 것. READ COMMITTED로 방지.
>
> - **Non-Repeatable Read**: T1이 SELECT → T2가 UPDATE+COMMIT → T1이 같은 SELECT → 다른 값. REPEATABLE READ로 방지.
>
> - **Phantom Read**: T1이 `WHERE age > 20` 조회 → T2가 INSERT+COMMIT → T1이 같은 조회 → 행 수가 다름. SERIALIZABLE로 방지.

---

## Question 3 - 인덱스 [recall]
> 데이터베이스 인덱스의 역할과 클러스터드/논클러스터드 인덱스의 차이를 설명하세요.

> [!answer]- 정답 보기
> **인덱스**: B+ 트리 기반으로 검색 O(n) → O(log n) 단축. 책의 색인과 유사.
>
> **클러스터드**: 데이터가 인덱스 순서로 물리적 정렬. 테이블당 1개. MySQL InnoDB에서 PK가 클러스터드 인덱스. 범위 검색 매우 빠름.
>
> **논클러스터드**: 별도 인덱스 구조에 값+PK 포인터 저장. 테이블당 여러 개 가능. PK로 다시 데이터를 찾는 이중 탐색 발생.

---

## Question 4 - 인덱스 미사용 [application]
> 아래 쿼리에서 인덱스가 사용되지 않는 이유와 수정 방법을 설명하세요.
> ```sql
> WHERE YEAR(created_at) = 2024
> WHERE name LIKE '%김'
> WHERE user_id = '123'  -- user_id는 INT 타입
> ```

> [!answer]- 정답 보기
> 1. `YEAR(created_at) = 2024` → 함수 적용으로 인덱스 무효화
>    수정: `WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'`
>
> 2. `LIKE '%김'` → 앞쪽 와일드카드로 인덱스 선두 컬럼 비교 불가
>    수정: `LIKE '김%'` (앞쪽 와일드카드 제거)
>
> 3. `user_id = '123'` → 묵시적 형변환 (INT → VARCHAR) 발생 → 인덱스 무효
>    수정: `WHERE user_id = 123` (타입 일치)

---

## Question 5 - JOIN [application]
> 주문한 적 없는 고객 목록을 조회하는 SQL을 두 가지 방법으로 작성하세요.

> [!answer]- 정답 보기
> ```sql
> -- 방법 1: LEFT JOIN + IS NULL
> SELECT u.id, u.name
> FROM users u
> LEFT JOIN orders o ON u.id = o.user_id
> WHERE o.order_id IS NULL;
>
> -- 방법 2: NOT EXISTS
> SELECT u.id, u.name
> FROM users u
> WHERE NOT EXISTS (
>   SELECT 1 FROM orders o WHERE o.user_id = u.id
> );
>
> -- 방법 3: NOT IN (NULL 주의!)
> SELECT id, name FROM users
> WHERE id NOT IN (SELECT user_id FROM orders WHERE user_id IS NOT NULL);
> ```
> NOT IN은 서브쿼리에 NULL이 있으면 의도와 다른 결과 → NOT EXISTS 권장.

---

## Question 6 - 정규화 [recall]
> 제1, 2, 3 정규형의 조건과 각각 제거하는 이상을 설명하세요.

> [!answer]- 정답 보기
> - **1NF**: 모든 속성이 **원자값** (다중값, 반복 그룹 제거). 예: {수학, 영어, 과학} → 행으로 분리
>
> - **2NF**: 1NF + **부분 함수 종속 제거**. 비PK 속성이 복합PK 전체에 종속해야 함. 예: (학번, 과목코드) PK에서 이름이 학번에만 종속 → 학생 테이블 분리
>
> - **3NF**: 2NF + **이행 함수 종속 제거**. 비PK → 비PK 종속 제거. 예: 학번→학과코드→학과명에서 학과 테이블 분리
<!--ID: 1772556109858-->


---

## Question 7 - N+1 문제 [application]
> ORM을 사용할 때 발생하는 N+1 문제를 설명하고 해결 방법을 설명하세요.

> [!answer]- 정답 보기
> **N+1 문제**: 컬렉션 1번 조회(1) + 각 항목별 추가 조회(N회) = N+1번 쿼리 실행
>
> ```python
> # 나쁜 예 (N+1)
> orders = Order.findAll()         # 쿼리 1번
> for order in orders:
>     user = order.getUser()       # 주문마다 쿼리 (N번)
> ```
>
> **해결책**:
> 1. **JOIN/Eager Loading**: 처음부터 관련 데이터 함께 조회 (`JOIN FETCH`)
> 2. **IN절 배치 조회**: user_id 목록 수집 후 `WHERE id IN (...)` 한 번에
> 3. **DataLoader 패턴**: GraphQL에서 사용, 배치 처리

---

## Question 8 - CAP 정리 [recall]
> CAP 정리를 설명하고, MongoDB와 Cassandra가 각각 어떤 특성을 선택하는지 설명하세요.

> [!answer]- 정답 보기
> **CAP 정리**: 분산 시스템에서 일관성(C), 가용성(A), 분단 허용(P) 세 가지를 동시에 만족할 수 없음. 네트워크 분단(P)은 피할 수 없으므로 실질적으로 CP vs AP 선택.
>
> - **MongoDB = CP**: 분단 발생 시 일부 노드 응답 중단, 일관성 유지. Primary 선출 후 서비스 재개.
>
> - **Cassandra = AP**: 분단 발생해도 모든 노드 응답, 대신 일시적 데이터 불일치 허용. 결국 일관성 수렴(Eventually Consistent).

---

## Question 9 - Redis 활용 [application]
> 실시간 인기 게시글 순위 기능을 Redis로 구현하는 방법을 설명하세요.

> [!answer]- 정답 보기
> **Redis Sorted Set** 활용:
>
> ```
> ZADD ranking 1500 "게시글:1"   -- 점수:1500, 게시글1
> ZADD ranking 2300 "게시글:2"   -- 조회수/좋아요 증가마다 업데이트
> ZINCRBY ranking 1 "게시글:1"   -- 조회 시 점수 1 증가
>
> ZREVRANGE ranking 0 9 WITHSCORES  -- 상위 10개 내림차순 조회
> ```
>
> - 삽입/업데이트/조회 모두 **O(log n)** 또는 O(log n + k)
> - DB까지 가지 않고 메모리에서 처리 → 초고속
> - TTL 설정으로 일정 기간 후 자동 만료

---

## Question 10 - 커버링 인덱스 [application]
> 커버링 인덱스란 무엇이며, 언제 활용할 수 있는지 예시와 함께 설명하세요.

> [!answer]- 정답 보기
> **커버링 인덱스**: 쿼리에 필요한 모든 컬럼이 인덱스에 포함되어 **테이블 접근 없이** 인덱스만으로 결과를 완성하는 것.
>
> ```sql
> -- 인덱스: (user_id, order_date, status)
> SELECT user_id, order_date, status  -- 인덱스 포함 컬럼만
> FROM orders
> WHERE user_id = 1;
> -- EXPLAIN: Extra = "Using index" → 테이블 접근 없음
>
> -- 반면 SELECT * 하면 인덱스에 없는 컬럼(amount 등) 때문에 테이블 접근 필요
> ```
>
> 대용량 페이지네이션에도 활용: 먼저 커버링 인덱스로 PK만 조회 후 JOIN.

---

## Question 11 - SQL 실행 순서 [recall]
> SQL 쿼리의 논리적 실행 순서를 나열하고, WHERE와 HAVING의 차이를 설명하세요.

> [!answer]- 정답 보기
> **실행 순서**: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
>
> - **WHERE**: GROUP BY **이전** 실행. 개별 **행** 필터링. 집계 함수 사용 불가.
> - **HAVING**: GROUP BY **이후** 실행. **그룹** 필터링. 집계 함수 사용 가능.
>
> ```sql
> SELECT department, AVG(salary)
> FROM employees
> WHERE status = 'active'          -- 행 필터 (WHERE)
> GROUP BY department
> HAVING AVG(salary) > 5000000;    -- 그룹 필터 (HAVING)
> ```

---

## Question 12 - 역정규화 [analysis]
> 언제 역정규화를 적용해야 하는지, 트레이드오프를 설명하세요.

> [!answer]- 정답 보기
> **역정규화 적용 상황**:
> - 복잡한 JOIN이 성능 병목일 때
> - 집계 값을 자주 조회할 때 (댓글 수를 posts 테이블에 캐싱)
> - OLAP/리포팅 쿼리 최적화 (Star Schema)
>
> **트레이드오프**:
> - 장점: JOIN 감소 → 조회 성능 향상
> - 단점: 데이터 중복 → 갱신 이상 발생 가능, 쓰기 성능 저하, 무결성 관리 필요
>
> **원칙**: 먼저 정규화로 설계하고, **성능 문제가 측정·확인된 경우에만** 역정규화 적용.

---

## Question 13 - 윈도우 함수 [application]
> 각 부서에서 급여 순위 1~3위인 직원을 조회하는 SQL을 작성하세요.

> [!answer]- 정답 보기
> ```sql
> WITH ranked AS (
>   SELECT
>     name,
>     department,
>     salary,
>     RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
>   FROM employees
> )
> SELECT name, department, salary, dept_rank
> FROM ranked
> WHERE dept_rank <= 3
> ORDER BY department, dept_rank;
> ```
>
> - `PARTITION BY department`: 부서별로 독립적 순위 계산
> - `RANK()`: 동점자는 같은 순위, 다음 순위 건너뜀
> - `DENSE_RANK()`: 동점자 같은 순위, 건너뜀 없음

---

## Question 14 - 데드락 [application]
> 데이터베이스 데드락이 발생하는 시나리오를 설명하고, 예방/해결 방법을 설명하세요.

> [!answer]- 정답 보기
> **발생 시나리오**:
> - T1: users 테이블 락 → orders 테이블 락 대기
> - T2: orders 테이블 락 → users 테이블 락 대기
> - 서로 대기 → 무한 대기 (데드락)
>
> **예방**:
> 1. 락 획득 순서 고정 (항상 A 먼저, 그 다음 B)
> 2. 트랜잭션을 짧게 유지 (락 보유 시간 최소화)
> 3. SELECT FOR UPDATE로 미리 락 획득
>
> **해결**:
> - DBMS가 자동 감지 → **Victim(피해자) 선택하여 롤백**
> - 애플리케이션에서 재시도 로직 구현

---

## Question 15 - RDBMS vs NoSQL 선택 [analysis]
> 다음 서비스에 RDBMS와 NoSQL 중 무엇을 선택할지 이유와 함께 설명하세요.
> (a) 인터넷 뱅킹, (b) 실시간 채팅 메시지, (c) 상품 카탈로그

> [!answer]- 정답 보기
> **(a) 인터넷 뱅킹 → RDBMS (PostgreSQL/MySQL)**
> 이유: **ACID 트랜잭션** 필수 (잔액 정확성), 복잡한 관계(계좌-거래-사용자), 강한 일관성 필요
>
> **(b) 실시간 채팅 → Cassandra 또는 Redis**
> 이유: 대용량 쓰기 (초당 수만 메시지), 시계열 데이터, 빠른 조회 필요. 최종 일관성 허용 가능.
> 또는 Redis Pub/Sub 실시간 전달 + Cassandra 영구 저장
>
> **(c) 상품 카탈로그 → MongoDB**
> 이유: 상품마다 속성이 다름 (전자제품 vs 의류), **유연한 스키마** 필요. 읽기 많음, 쓰기 적음. 빠른 개발.

---

> [!summary]- 패턴 요약 (클릭하여 보기)
> | Keyword | Answer |
> |---------|--------|
> | ACID | 원자·일관·격리·지속 |
> | Dirty Read 방지 | READ COMMITTED |
> | Phantom Read 완전 방지 | SERIALIZABLE |
> | 인덱스 자료구조 | B+ 트리 |
> | 클러스터드 인덱스 수 | 테이블당 1개 |
> | CAP 분산 시스템 | P 필수 → CP vs AP |
> | Redis 순위 | Sorted Set |
> | N+1 해결 | JOIN/Eager Loading |
