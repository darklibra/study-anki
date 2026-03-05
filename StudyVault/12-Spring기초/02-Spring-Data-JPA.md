---
tags:
  - spring
  - jpa
  - hibernate
  - repository
  - transaction
  - n-plus-one
  - auditing
source_pdf: Spring기초
part: 12
keywords:
  - Entity
  - EntityManager
  - PersistenceContext
  - JPQL
  - JpaRepository
  - Transactional
  - Propagation
  - Isolation
  - N+1
  - EntityGraph
  - FetchJoin
  - Pageable
  - Auditing
---

# Spring Data JPA

## 개요

Spring Data JPA는 JPA(Java Persistence API) 위에 Repository 추상화 레이어를 제공한다. 반복적인 CRUD 코드를 자동으로 구현하고, 메서드 이름으로 쿼리를 생성한다.

```
애플리케이션
    │
    ▼
Spring Data JPA (Repository 인터페이스 + 자동 구현체)
    │
    ▼
JPA API (EntityManager, JPQL)
    │
    ▼
Hibernate (JPA 구현체)
    │
    ▼
JDBC / DataSource
    │
    ▼
데이터베이스
```

---

## JPA 핵심 개념

### Entity

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "user_name", nullable = false, length = 50)
    private String name;

    @Column(unique = true)
    private String email;

    @Enumerated(EnumType.STRING)
    private UserRole role;
}
```

### @GeneratedValue 전략

| 전략 | 설명 | DB 지원 |
|------|------|---------|
| `IDENTITY` | DB AUTO_INCREMENT | MySQL, PostgreSQL |
| `SEQUENCE` | DB Sequence 사용 | Oracle, PostgreSQL |
| `TABLE` | 키 생성 전용 테이블 | 모든 DB (비권장) |
| `AUTO` | DB 방언에 따라 자동 선택 | 기본값 |

### EntityManager & PersistenceContext

```java
@Repository
public class UserRepository {
    @PersistenceContext
    private EntityManager em;

    public void save(User user) {
        em.persist(user);    // 비영속 → 영속
    }

    public User find(Long id) {
        return em.find(User.class, id);  // 1차 캐시 조회 후 DB
    }

    public void remove(User user) {
        em.remove(user);     // 영속 → 삭제 예약
    }
}
```

### 엔티티 생명주기

```
new User()          ← 비영속 (transient)
    │
em.persist(user)    ← 영속 (managed) — 1차 캐시에 저장
    │
트랜잭션 종료       ← flush() → DB 반영
    │
em.detach(user)     ← 준영속 (detached) — 더 이상 관리 안 됨
    │
em.remove(user)     ← 삭제 (removed) — 트랜잭션 종료 시 DELETE
```

---

## 연관관계 매핑

```java
@Entity
public class Order {
    @Id @GeneratedValue
    private Long id;

    // 다대일: Order N → User 1
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;

    // 일대다: Order 1 → OrderItem N
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
}

@Entity
public class OrderItem {
    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id")
    private Order order;    // 연관관계의 주인 (FK 보유)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id")
    private Product product;

    private int quantity;
}
```

> [!important] 연관관계 주인
> - `@OneToMany(mappedBy = "order")`: mappedBy가 있는 쪽은 **조회 전용**
> - FK를 가진 쪽(`@ManyToOne`)이 **연관관계의 주인**
> - 주인 쪽에 값을 세팅해야 DB에 반영된다

---

## Repository 패턴

### Repository 인터페이스 계층

```
Repository (마커 인터페이스)
    │
CrudRepository<T, ID>           — save, findById, findAll, delete, count
    │
PagingAndSortingRepository      — findAll(Pageable), findAll(Sort)
    │
JpaRepository<T, ID>            — flush, saveAll, deleteAllInBatch, getOne
```

```java
public interface UserRepository extends JpaRepository<User, Long> {
    // Spring Data JPA가 구현체 자동 생성
}
```

### 메서드 이름 기반 쿼리 (Query Derivation)

```java
public interface UserRepository extends JpaRepository<User, Long> {

    // SELECT * FROM users WHERE name = ?
    List<User> findByName(String name);

    // SELECT * FROM users WHERE email = ? AND active = ?
    Optional<User> findByEmailAndActive(String email, boolean active);

    // SELECT * FROM users WHERE age BETWEEN ? AND ?
    List<User> findByAgeBetween(int min, int max);

    // SELECT * FROM users WHERE age < ?
    List<User> findByAgeLessThan(int age);

    // SELECT * FROM users WHERE name LIKE ?
    List<User> findByNameLike(String pattern);       // % 직접 포함
    List<User> findByNameContaining(String keyword); // %keyword% 자동

    // SELECT * FROM users WHERE name IN (?, ?, ...)
    List<User> findByNameIn(List<String> names);

    // SELECT * FROM users ORDER BY name DESC
    List<User> findByActiveOrderByNameDesc(boolean active);

    // SELECT COUNT(*) FROM users WHERE role = ?
    long countByRole(UserRole role);

    // DELETE FROM users WHERE active = ?
    void deleteByActive(boolean active);

    // SELECT CASE WHEN COUNT(*) > 0 THEN true ELSE false END WHERE email = ?
    boolean existsByEmail(String email);
}
```

### 지원 키워드

| 키워드 | 예시 | JPQL |
|--------|------|------|
| `And` | findByNameAndAge | ... WHERE name=? AND age=? |
| `Or` | findByNameOrEmail | ... WHERE name=? OR email=? |
| `Between` | findByAgeBetween | ... WHERE age BETWEEN ? AND ? |
| `LessThan` | findByAgeLessThan | ... WHERE age < ? |
| `GreaterThan` | findByAgeGreaterThan | ... WHERE age > ? |
| `IsNull` | findByDeletedAtIsNull | ... WHERE deleted_at IS NULL |
| `In` | findByIdIn | ... WHERE id IN (?,?,?) |
| `Like` | findByNameLike | ... WHERE name LIKE ? |
| `Containing` | findByNameContaining | ... WHERE name LIKE %?% |
| `StartingWith` | findByNameStartingWith | ... WHERE name LIKE ?% |
| `OrderBy` | findByActiveOrderByName | ... ORDER BY name |
| `Desc` | findByActiveOrderByNameDesc | ... ORDER BY name DESC |
| `Top` / `First` | findTop3ByAge | ... LIMIT 3 |

---

## @Query 어노테이션

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    // JPQL — 엔티티/필드 이름 기준
    @Query("SELECT o FROM Order o WHERE o.user.id = :userId AND o.status = :status")
    List<Order> findByUserIdAndStatus(@Param("userId") Long userId,
                                      @Param("status") OrderStatus status);

    // Native Query — 실제 SQL
    @Query(value = "SELECT * FROM orders WHERE created_at > NOW() - INTERVAL 7 DAY",
           nativeQuery = true)
    List<Order> findRecentOrders();

    // 벌크 수정 (영속성 컨텍스트 우회)
    @Modifying
    @Transactional
    @Query("UPDATE User u SET u.active = false WHERE u.lastLoginAt < :cutoff")
    int deactivateInactiveUsers(@Param("cutoff") LocalDateTime cutoff);
}
```

> [!warning] @Modifying 주의사항
> - `UPDATE`, `DELETE` JPQL에는 반드시 `@Modifying` 필요
> - `@Modifying(clearAutomatically = true)`: 실행 후 영속성 컨텍스트 자동 clear
> - 벌크 연산 후 영속성 컨텍스트를 clear하지 않으면 조회 시 캐시된 낡은 데이터가 반환될 수 있다

---

## @Transactional

### 주요 속성

```java
@Transactional(
    propagation = Propagation.REQUIRED,   // 트랜잭션 전파
    isolation = Isolation.READ_COMMITTED, // 격리 수준
    readOnly = false,                     // 읽기 전용 여부
    timeout = 30,                         // 초 단위 타임아웃
    rollbackFor = Exception.class         // 롤백 대상 예외
)
public void businessMethod() { ... }
```

### 트랜잭션 전파(Propagation) 레벨

| 전파 속성 | 기존 트랜잭션 있을 때 | 없을 때 | 설명 |
|-----------|-------------------|---------|------|
| `REQUIRED` (기본) | 기존 트랜잭션 참여 | 새로 생성 | 대부분의 서비스 메서드 |
| `REQUIRES_NEW` | 기존 일시 중단, 새 TX 생성 | 새로 생성 | 독립적 커밋/롤백 필요 시 |
| `SUPPORTS` | 기존 트랜잭션 참여 | 트랜잭션 없이 실행 | 트랜잭션 있어도 없어도 OK |
| `NOT_SUPPORTED` | 기존 일시 중단 | 트랜잭션 없이 실행 | 트랜잭션 없이 실행 강제 |
| `MANDATORY` | 기존 트랜잭션 참여 | 예외 발생 | 반드시 트랜잭션 안에서 호출 |
| `NEVER` | 예외 발생 | 트랜잭션 없이 실행 | 트랜잭션 안에서 호출 금지 |
| `NESTED` | 중첩 트랜잭션 (Savepoint) | 새로 생성 | 부분 롤백 가능 |

> [!important] REQUIRES_NEW vs NESTED
> - `REQUIRES_NEW`: 완전히 독립된 트랜잭션. 외부 TX 롤백과 무관
> - `NESTED`: Savepoint 활용. 내부 롤백 시 Savepoint까지만 롤백. 외부 롤백 시 내부도 롤백 (JPA보다 JDBC에서 주로 사용)

### 격리 수준(Isolation Level)

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 특징 |
|-----------|-----------|---------------------|--------------|------|
| `READ_UNCOMMITTED` | 발생 | 발생 | 발생 | 성능 최고, 정합성 최저 |
| `READ_COMMITTED` | 방지 | 발생 | 발생 | 대부분 DB 기본값 |
| `REPEATABLE_READ` | 방지 | 방지 | 발생 | MySQL InnoDB 기본값 |
| `SERIALIZABLE` | 방지 | 방지 | 방지 | 성능 최저, 정합성 최고 |

```
Dirty Read      : 다른 TX가 수정 중인 커밋 안 된 데이터 읽기
Non-Rep. Read   : 같은 TX 내 같은 조회인데 결과가 달라짐 (수정)
Phantom Read    : 같은 TX 내 같은 조회인데 행 개수가 달라짐 (삽입/삭제)
```

### readOnly = true 최적화

```java
@Transactional(readOnly = true)  // 조회 전용 최적화
public List<User> findAllUsers() {
    return userRepository.findAll();
    // Hibernate: flush 생략, 변경감지 스킵 → 성능 향상
    // DB Replication 환경: Slave DB로 라우팅 가능
}
```

---

## 페이징 & 정렬

```java
// Pageable 생성
Pageable pageable = PageRequest.of(
    0,              // page (0-based)
    10,             // size
    Sort.by(Sort.Direction.DESC, "createdAt")
);

// Repository 호출
Page<User> page = userRepository.findAll(pageable);

// Page<T> 주요 메서드
page.getContent();        // 현재 페이지 데이터 List
page.getTotalElements();  // 전체 데이터 수
page.getTotalPages();     // 전체 페이지 수
page.getNumber();         // 현재 페이지 번호
page.isFirst();           // 첫 페이지 여부
page.hasNext();           // 다음 페이지 여부

// Slice<T>: totalCount 쿼리 없이 다음 페이지 존재 여부만 확인
// 무한 스크롤 UI에 적합
Slice<User> slice = userRepository.findAll(pageable);
slice.hasNext();          // 다음 슬라이스 존재 여부
```

---

## JPA N+1 문제

### 문제 발생 원인

```java
// Order 10건 조회 → SELECT * FROM orders (1번)
List<Order> orders = orderRepository.findAll();

for (Order order : orders) {
    // LAZY Loading: order마다 user 조회 → SELECT * FROM users WHERE id=? (N번)
    System.out.println(order.getUser().getName());
}
// 총 쿼리: 1 + N = 11번 실행 ← N+1 문제!
```

### 해결 방법 1: Fetch Join (JPQL)

```java
@Query("SELECT o FROM Order o JOIN FETCH o.user")
List<Order> findAllWithUser();
// SELECT * FROM orders o INNER JOIN users u ON o.user_id = u.id
// 단 1번 쿼리로 Order + User 함께 조회
```

### 해결 방법 2: @EntityGraph

```java
@EntityGraph(attributePaths = {"user", "items"})
@Query("SELECT o FROM Order o")
List<Order> findAllWithUserAndItems();
// LEFT OUTER JOIN으로 연관 엔티티 즉시 로딩
```

### 해결 방법 3: @BatchSize

```java
@BatchSize(size = 100)
@OneToMany(mappedBy = "order")
private List<OrderItem> items;
// SELECT * FROM order_items WHERE order_id IN (1,2,...,100)
// N번 → 1번(또는 ceil(N/size))으로 감소
```

> [!warning] N+1 문제 핵심
> - **원인**: `FetchType.LAZY` + 연관 엔티티 루프 접근
> - **Fetch Join 주의**: 컬렉션 Fetch Join 시 **페이징 불가** (메모리에서 페이징, 경고 발생)
> - 컬렉션 페이징 필요 시 `@BatchSize` 또는 `@EntityGraph` 활용

### Lazy vs Eager Loading 비교

| 항목 | LAZY (지연) | EAGER (즉시) |
|------|------------|-------------|
| 로딩 시점 | 실제 접근할 때 | 엔티티 로딩과 동시에 |
| 기본값 | @OneToMany, @ManyToMany | @ManyToOne, @OneToOne |
| 권장 | 권장 (기본 사용) | 비권장 (N+1 위험) |
| 특이사항 | 트랜잭션 밖에서 접근 시 LazyInitializationException | - |

---

## JPA Auditing

```java
// 1. @EnableJpaAuditing 활성화
@SpringBootApplication
@EnableJpaAuditing
public class Application { ... }

// 2. BaseEntity 정의
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}

// 3. 엔티티에 상속
@Entity
public class Post extends BaseEntity {
    @Id @GeneratedValue
    private Long id;
    private String title;
}

// 4. @CreatedBy, @LastModifiedBy 사용 시 AuditorAware 구현 필요
@Component
public class SecurityAuditorAware implements AuditorAware<String> {
    @Override
    public Optional<String> getCurrentAuditor() {
        return Optional.ofNullable(
            SecurityContextHolder.getContext()
                .getAuthentication()
                .getName()
        );
    }
}
```

---

## Related Concepts

- [[01-Spring-Web-MVC]] — Controller, Form 처리
- [[03-Spring-Config-Testing]] — @DataJpaTest, 테스트
- [[05-Spring-AOP]] — @Transactional 내부 동작 (AOP 프록시)
