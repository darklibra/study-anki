---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH06-2
keywords: RDBMS, table, key, constraint, join, foreign key, primary key, ERD
---

# RDBMS 기본 (★★★)

#cs #database #rdbms #sql #key #join

## Overview Table

| 개념 | 설명 |
|------|------|
| 관계 모델 | 테이블(릴레이션)로 데이터 표현 |
| 기본키(PK) | 행을 고유 식별하는 컬럼 |
| 외래키(FK) | 다른 테이블 PK 참조 |
| 조인(JOIN) | 여러 테이블 결합 |

## 관계형 모델 기본 용어

```
테이블(Table) = 릴레이션(Relation)
행(Row)       = 튜플(Tuple)    = 레코드(Record)
열(Column)    = 속성(Attribute) = 필드(Field)
```

```
┌─────────────────────────────────────┐
│  users 테이블                        │
├────┬──────────┬───────────┬──────────┤
│ id │ name     │ email     │ age      │  ← 열(Column/Attribute)
├────┼──────────┼───────────┼──────────┤
│  1 │ 김철수   │ kim@...   │ 25       │  ← 행(Row/Tuple)
│  2 │ 이영희   │ lee@...   │ 30       │
└────┴──────────┴───────────┴──────────┘
```

## 키 (Key) 종류

| 키 종류 | 설명 |
|--------|------|
| **기본키(Primary Key, PK)** | 행을 고유하게 식별 — NULL 불가, 유일성 보장 |
| **외래키(Foreign Key, FK)** | 다른 테이블의 PK를 참조 — 참조 무결성 |
| **후보키(Candidate Key)** | PK가 될 수 있는 컬럼 집합 |
| **슈퍼키(Super Key)** | 유일성을 만족하는 모든 컬럼 조합 |
| **대리키(Surrogate Key)** | 인위적으로 만든 PK (auto_increment id) |
| **복합키(Composite Key)** | 여러 컬럼의 조합으로 구성된 PK |

## 무결성 제약 조건

| 제약 | 설명 |
|------|------|
| **개체 무결성** | PK는 NULL 불가, 유일해야 함 |
| **참조 무결성** | FK는 참조 대상 PK가 존재해야 함 |
| **도메인 무결성** | 컬럼 값이 정의된 도메인(타입, 범위) 내여야 함 |
| **NULL 무결성** | NOT NULL 컬럼에 NULL 불가 |

### 외래키 참조 액션

```sql
CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  user_id INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
    ON DELETE CASCADE    -- 부모 삭제 시 자식도 삭제
    ON UPDATE CASCADE    -- 부모 수정 시 자식도 수정
);
```

| 액션 | 설명 |
|------|------|
| `CASCADE` | 부모 변경 시 자식도 연쇄 변경 |
| `SET NULL` | 부모 삭제 시 자식 FK를 NULL로 |
| `RESTRICT` | 자식이 있으면 부모 삭제 거부 |
| `NO ACTION` | RESTRICT와 유사 (지연 검사) |

## JOIN

### INNER JOIN (교집합)

```sql
SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
-- 양쪽 모두에 일치하는 행만 반환
```

### LEFT (OUTER) JOIN

```sql
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- 왼쪽(users) 모두 + 오른쪽 매칭 (없으면 NULL)
```

### RIGHT (OUTER) JOIN

오른쪽 테이블 모두 + 왼쪽 매칭 (없으면 NULL)

### FULL OUTER JOIN

양쪽 모두 (MySQL은 UNION으로 구현)

### CROSS JOIN

양쪽 모든 행의 조합 (카르테시안 곱) — WHERE로 필터링하지 않으면 위험

### JOIN 시각화

```
A = [1, 2, 3]   B = [2, 3, 4]

INNER JOIN:    [2, 3]
LEFT JOIN:     [1, 2, 3] (4는 없음)
RIGHT JOIN:    [2, 3, 4] (1은 없음)
FULL OUTER:    [1, 2, 3, 4]
```

## 집계 함수 & GROUP BY

```sql
SELECT department, COUNT(*), AVG(salary), MAX(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 5000000;  -- 그룹 조건은 HAVING
```

> [!important] WHERE vs HAVING
> - **WHERE**: 행 필터링 (GROUP BY 이전)
> - **HAVING**: 그룹 필터링 (GROUP BY 이후)

## 서브쿼리 (Subquery)

```sql
-- 평균 급여보다 많이 받는 직원
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- EXISTS 사용
SELECT name FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

## DDL vs DML vs DCL

| 분류 | 명령어 | 설명 |
|------|--------|------|
| **DDL** (Data Definition) | CREATE, ALTER, DROP, TRUNCATE | 스키마 정의 |
| **DML** (Data Manipulation) | SELECT, INSERT, UPDATE, DELETE | 데이터 조작 |
| **DCL** (Data Control) | GRANT, REVOKE | 권한 제어 |
| **TCL** (Transaction Control) | COMMIT, ROLLBACK, SAVEPOINT | 트랜잭션 제어 |

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| PK 특성 | **NULL 불가, 유일성 보장** |
| FK 역할 | **참조 무결성** (다른 테이블 PK 참조) |
| INNER vs LEFT JOIN | INNER=교집합, LEFT=**왼쪽 전체+매칭** |
| WHERE vs HAVING | WHERE=행 필터, HAVING=**그룹 필터** |
| DDL vs DML | DDL=스키마 정의, DML=**데이터 조작** |
| ON DELETE CASCADE | 부모 삭제 시 **자식도 함께 삭제** |

## Related Notes
- [[01-데이터베이스-개요]]
- [[03-SQL]]
- [[05-DB설계-정규화]]
