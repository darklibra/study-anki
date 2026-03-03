---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH06-3
keywords: SQL, SELECT, JOIN, subquery, window function, aggregate, index
---

# SQL 핵심 문법 (★★★)

#cs #database #sql #query

## Overview Table

| SQL 카테고리 | 주요 명령어 |
|-----------|-----------|
| 데이터 조회 | SELECT, WHERE, ORDER BY, LIMIT |
| 데이터 조작 | INSERT, UPDATE, DELETE |
| 집계 | GROUP BY, HAVING, COUNT, SUM, AVG |
| 조인 | INNER/LEFT/RIGHT JOIN |
| 고급 | 서브쿼리, CTE, 윈도우 함수 |

## SELECT 기본 문법

```sql
SELECT column1, column2, ...   -- 조회할 컬럼
FROM table_name                -- 테이블
WHERE condition                -- 행 필터
GROUP BY column                -- 그룹화
HAVING group_condition         -- 그룹 필터
ORDER BY column [ASC|DESC]     -- 정렬
LIMIT n OFFSET m;              -- 페이지네이션
```

### SQL 실행 순서

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

> [!important] SQL 실행 순서
> 작성 순서와 다름! FROM이 가장 먼저, SELECT는 나중에 실행.
> 따라서 **WHERE절에서 SELECT의 alias 사용 불가**, HAVING에서는 가능(그룹 이후)

## 데이터 조작

### INSERT

```sql
-- 단일 행
INSERT INTO users (name, email, age)
VALUES ('김철수', 'kim@email.com', 25);

-- 다중 행
INSERT INTO users (name, email)
VALUES ('이영희', 'lee@email.com'),
       ('박민준', 'park@email.com');
```

### UPDATE

```sql
UPDATE users
SET age = 26, email = 'new@email.com'
WHERE id = 1;
```

> [!warning] UPDATE without WHERE
> WHERE 없이 UPDATE → **전체 행 수정**! 항상 WHERE 확인 후 실행.

### DELETE vs TRUNCATE

| | DELETE | TRUNCATE |
|-|--------|----------|
| WHERE 조건 | 가능 | 불가 (전체 삭제) |
| 롤백 | 가능 (DML) | 불가 (DDL) |
| 속도 | 느림 | 빠름 |
| 트리거 | 발동 | 발동 안 함 |

## 주요 조건식

```sql
-- BETWEEN
WHERE age BETWEEN 20 AND 30  -- 20 이상 30 이하

-- IN
WHERE department IN ('개발', '기획', '디자인')

-- LIKE (패턴 매칭)
WHERE name LIKE '김%'    -- 김으로 시작
WHERE name LIKE '%수'    -- 수로 끝
WHERE name LIKE '%철%'   -- 철 포함

-- IS NULL / IS NOT NULL
WHERE email IS NULL
WHERE phone IS NOT NULL

-- CASE WHEN
SELECT name,
  CASE
    WHEN age < 20 THEN '미성년'
    WHEN age < 65 THEN '성인'
    ELSE '노인'
  END AS age_group
FROM users;
```

## 집계 함수

```sql
SELECT
  COUNT(*)        AS 전체_행_수,
  COUNT(email)    AS email_있는_수,  -- NULL 제외
  SUM(salary)     AS 급여_합계,
  AVG(salary)     AS 평균_급여,
  MAX(salary)     AS 최고_급여,
  MIN(salary)     AS 최저_급여
FROM employees;
```

## GROUP BY & HAVING

```sql
-- 부서별 평균 급여가 500만원 이상인 부서
SELECT department, COUNT(*) AS 인원수, AVG(salary) AS 평균급여
FROM employees
GROUP BY department
HAVING AVG(salary) >= 5000000
ORDER BY 평균급여 DESC;
```

## JOIN 실전 예시

```sql
-- 주문한 적 있는 고객과 주문 정보
SELECT u.name, o.order_date, p.product_name
FROM users u
INNER JOIN orders o ON u.id = o.user_id
INNER JOIN products p ON o.product_id = p.id
WHERE o.order_date >= '2024-01-01';

-- 주문이 없는 고객 찾기
SELECT u.name
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.order_id IS NULL;
```

## 서브쿼리 (Subquery)

```sql
-- 스칼라 서브쿼리 (단일 값 반환)
SELECT name, salary,
  (SELECT AVG(salary) FROM employees) AS avg_salary
FROM employees;

-- 인라인 뷰 (FROM절 서브쿼리)
SELECT dept, avg_sal
FROM (
  SELECT department AS dept, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY department
) dept_avg
WHERE avg_sal > 5000000;

-- EXISTS
SELECT name FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id
);

-- NOT IN 주의: NULL이 있으면 예상과 다른 결과!
-- EXISTS/NOT EXISTS 권장
```

## CTE (Common Table Expression)

```sql
-- WITH절로 임시 이름 부여
WITH dept_avg AS (
  SELECT department, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY department
),
high_dept AS (
  SELECT department FROM dept_avg WHERE avg_sal > 5000000
)
SELECT e.name, e.salary
FROM employees e
JOIN high_dept h ON e.department = h.department;
```

- 가독성 향상, 재사용 가능, 재귀 CTE로 계층 구조 표현 가능

## 윈도우 함수 (Window Function)

```sql
-- RANK: 순위 (동점 건너뜀), DENSE_RANK: 순위 (동점 안 건너뜀)
-- ROW_NUMBER: 고유 번호

SELECT name, salary, department,
  RANK() OVER (ORDER BY salary DESC) AS 전체_순위,
  RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS 부서내_순위,
  ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS 부서내_번호,
  SUM(salary) OVER (PARTITION BY department) AS 부서_급여_합계,
  LAG(salary) OVER (ORDER BY salary DESC) AS 이전_급여
FROM employees;
```

- `PARTITION BY`: 그룹 정의 (GROUP BY와 달리 행 유지)
- `ORDER BY`: 윈도우 내 정렬

## 뷰 (View)

```sql
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active';

SELECT * FROM active_users;  -- 일반 테이블처럼 사용
```

- 가상 테이블 (실제 데이터 저장 안 함)
- 복잡한 쿼리 단순화, 보안 (특정 컬럼 숨기기)

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| SQL 실행 순서 | FROM→WHERE→GROUP BY→HAVING→**SELECT**→ORDER BY |
| WHERE vs HAVING | WHERE=행 필터, HAVING=**그룹 집계 후 필터** |
| DELETE vs TRUNCATE | DELETE=롤백 가능, TRUNCATE=**롤백 불가, 빠름** |
| NOT IN with NULL | NULL 포함 시 결과 이상 → **NOT EXISTS 권장** |
| 윈도우 함수 | GROUP BY와 달리 **행을 유지**하며 집계 |
| CTE 목적 | 복잡한 쿼리 **가독성 향상**, 재사용 |
| RANK vs ROW_NUMBER | RANK=동점 같은 번호, ROW_NUMBER=**고유 번호** |

## Related Notes
- [[02-RDBMS기본]]
- [[04-효율적쿼리]]
- [[05-DB설계-정규화]]
