---
tags:
  - spring
  - practice
  - quiz
  - exam-prep
source_pdf: Spring기초
part: 12
keywords:
  - Controller
  - RestController
  - Transactional
  - N+1
  - AOP
  - Profile
  - MockBean
  - CGLIB
  - ConfigurationProperties
  - WebFlux
  - DataJpaTest
---

# Practice — Spring 기초

> 각 문제를 먼저 스스로 답해본 후 정답을 확인하세요.

---

**Q1. [@Controller vs @RestController] `@Controller` 메서드에서 `UserDto` 객체를 반환하면 어떻게 동작하는가? `@RestController`와 비교해 설명하라.**

> [!hint]- 힌트
> `@Controller`에서 객체를 반환하면 어떤 리졸버가 처리하려 하는가?

> [!answer]- 정답 보기
> **@Controller**에서 객체를 반환하면, Spring MVC는 그 객체를 **뷰 이름**으로 처리하려 시도한다. `UserDto` 자체를 String으로 변환한 값(e.g., `com.example.dto.UserDto@1a2b3c`)으로 ViewResolver가 뷰를 찾으려 하므로 **예외 또는 뷰 탐색 실패**가 발생한다. HTTP 응답 바디로 직렬화되지 않는다.
>
> **@RestController**는 `@Controller + @ResponseBody`의 합성 어노테이션이다. 메서드 반환값을 `HttpMessageConverter`(기본: Jackson의 `MappingJackson2HttpMessageConverter`)가 **JSON으로 직렬화하여 HTTP 응답 바디에 쓴다**. ViewResolver는 관여하지 않는다.
>
> 요약:
> | | 객체 반환 시 처리 |
> |---|---|
> | @Controller | ViewResolver → 뷰 탐색 (에러 발생) |
> | @RestController | HttpMessageConverter → JSON 직렬화 |
>
> `@Controller`에서 JSON을 반환하려면 메서드에 `@ResponseBody`를 추가해야 한다.

---

**Q2. [@Transactional 전파] `REQUIRES_NEW`와 `NESTED`의 차이를 설명하고, 외부 트랜잭션이 롤백될 때 각각 어떻게 동작하는지 설명하라.**

> [!hint]- 힌트
> Savepoint라는 개념과 연관 지어 생각해보자.

> [!answer]- 정답 보기
> **REQUIRES_NEW**:
> - 기존 트랜잭션을 **일시 중단(suspend)**하고 완전히 **독립된 새 트랜잭션**을 생성한다.
> - 내부 TX와 외부 TX는 완전히 분리된다.
> - 외부 TX가 롤백돼도 내부 TX는 이미 커밋됐으면 **유지된다**.
> - 내부 TX가 롤백돼도 외부 TX에 영향 없다.
> - 사용 사례: 감사 로그(audit log) — 메인 트랜잭션이 실패해도 로그는 남겨야 할 때.
>
> **NESTED**:
> - 기존 트랜잭션 안에 **Savepoint를 생성**하여 중첩 트랜잭션처럼 동작한다.
> - 내부 TX 롤백 시 Savepoint까지만 롤백 (외부 TX는 계속 진행 가능).
> - **외부 TX가 롤백되면 내부 TX도 함께 롤백된다** (외부 TX의 일부이기 때문).
> - JPA(Hibernate)와 함께 사용 시 주의 — Savepoint 지원이 DB/드라이버에 따라 다름.
> - Spring JPA에서는 NESTED 지원이 제한적이어서 주로 JDBC 레벨에서 사용.
>
> | | REQUIRES_NEW | NESTED |
> |---|---|---|
> | 격리성 | 완전 독립 | 외부 TX에 종속 |
> | 외부 롤백 영향 | 없음 | 내부도 롤백됨 |
> | 구현 방식 | 새 Connection/TX | Savepoint |

---

**Q3. [JPA N+1] JPA N+1 문제가 발생하는 근본 원인과, 해결 방법 3가지를 코드 예시와 함께 설명하라.**

> [!hint]- 힌트
> LAZY 로딩과 루프 접근의 조합을 생각해보자.

> [!answer]- 정답 보기
> **원인**: `@OneToMany` 또는 `@ManyToOne` 관계에서 `FetchType.LAZY`(지연 로딩) 설정 시, 부모 엔티티 N개를 조회한 후 각 엔티티의 연관 엔티티에 접근할 때마다 추가 SELECT가 발생한다.
>
> ```java
> // 1번 쿼리: SELECT * FROM orders
> List<Order> orders = orderRepository.findAll();
> // N번 쿼리: order마다 SELECT * FROM users WHERE id=?
> orders.forEach(o -> System.out.println(o.getUser().getName()));
> // 총 1 + N 쿼리
> ```
>
> **해결 방법 1 — Fetch Join (JPQL)**:
> ```java
> @Query("SELECT o FROM Order o JOIN FETCH o.user")
> List<Order> findAllWithUser();
> // 단 1번 쿼리: INNER JOIN으로 함께 조회
> // 단, 컬렉션 Fetch Join + 페이징은 메모리에서 처리되어 위험
> ```
>
> **해결 방법 2 — @EntityGraph**:
> ```java
> @EntityGraph(attributePaths = {"user"})
> @Query("SELECT o FROM Order o")
> List<Order> findAllWithUser();
> // LEFT OUTER JOIN으로 즉시 로딩
> ```
>
> **해결 방법 3 — @BatchSize**:
> ```java
> @BatchSize(size = 100)
> @OneToMany(mappedBy = "order")
> private List<OrderItem> items;
> // SELECT * FROM order_items WHERE order_id IN (1,2,...,100)
> // N번 → ceil(N/100)번으로 감소
> ```
>
> 컬렉션 페이징이 필요한 경우: Fetch Join 대신 `@BatchSize` 또는 별도 쿼리로 분리.

---

**Q4. [AOP Self-Invocation] 같은 클래스 내부에서 `this.method()`를 호출할 때 `@Transactional`이나 `@Cacheable` 같은 AOP가 적용되지 않는 이유를 설명하고, 해결 방법을 제시하라.**

> [!hint]- 힌트
> Spring AOP가 프록시 기반이라는 점을 생각해보자. 외부에서 호출 시와 내부 호출 시 무엇이 다른가?

> [!answer]- 정답 보기
> **이유**: Spring AOP는 **프록시 패턴** 기반으로 동작한다. 외부에서 빈의 메서드를 호출하면 프록시 객체를 통해 호출되고, 프록시가 Advice(트랜잭션 시작, 캐시 처리 등)를 실행한다. 그러나 같은 클래스 내부에서 `this.method()`를 호출하면 **프록시를 거치지 않고 실제 Target 객체의 메서드를 직접 호출**하기 때문에 AOP Advice가 실행되지 않는다.
>
> ```
> 외부 호출:  Client → [Proxy → Advice → Target.method()]  ← AOP 적용 O
> 내부 호출:  Target.outerMethod() → this.innerMethod()    ← Proxy 우회! AOP 적용 X
> ```
>
> **해결 방법 1 (권장) — 별도 Bean으로 분리**:
> ```java
> @Service
> public class OrderValidationService {
>     @Transactional(propagation = Propagation.REQUIRES_NEW)
>     public void validate(Long orderId) { ... }
> }
>
> @Service
> @RequiredArgsConstructor
> public class OrderService {
>     private final OrderValidationService validationService; // 다른 빈 주입
>
>     @Transactional
>     public void processOrder(Long orderId) {
>         validationService.validate(orderId);  // 프록시 거침 → AOP 적용
>     }
> }
> ```
>
> **해결 방법 2 — ApplicationContext로 프록시 참조**:
> ```java
> @Service
> public class OrderService {
>     @Autowired
>     private ApplicationContext ctx;
>
>     public void processOrder(Long orderId) {
>         ctx.getBean(OrderService.class).validate(orderId); // 프록시 인스턴스
>     }
> }
> ```
> (코드 가독성이 떨어져 비권장)

---

**Q5. [Profile] `spring.profiles.active=a,b`로 두 개의 프로파일을 활성화할 때, 같은 키에 대한 설정이 `application-a.yml`과 `application-b.yml`에 모두 존재하면 어떤 것이 우선 적용되는가?**

> [!hint]- 힌트
> 나중에 지정된 프로파일이 앞을 오버라이드한다는 원칙을 생각해보자.

> [!answer]- 정답 보기
> `spring.profiles.active=a,b`일 때, **나중에 나열된 `b`의 설정이 `a`의 설정을 오버라이드한다**.
>
> 즉, `application-b.yml`에 정의된 값이 최종적으로 적용된다.
>
> 우선순위 (높은 순):
> ```
> application-b.yml  (나중에 지정, 최우선)
>     ↑
> application-a.yml  (먼저 지정)
>     ↑
> application.yml    (기본)
> ```
>
> 예시:
> ```yaml
> # application-a.yml
> server.port: 8080
>
> # application-b.yml
> server.port: 9090
>
> # 결과: 9090 (b가 우선)
> ```
>
> 추가로, 프로퍼티 소스 전체 우선순위:
> CLI 인수 > 환경변수 > JVM 시스템 프로퍼티 > Profile yml > application.yml

---

**Q6. [@MockBean vs @Mock] `@WebMvcTest`에서 Service를 모킹할 때 `@MockBean`을 사용해야 하는 이유는? `@Mock`(Mockito)과의 차이를 설명하라.**

> [!hint]- 힌트
> Spring 컨텍스트에 빈이 등록되는지 여부를 생각해보자.

> [!answer]- 정답 보기
> **@Mock (Mockito)**:
> - Mockito 프레임워크가 생성하는 순수 Mock 객체
> - Spring 컨텍스트에 등록되지 않음
> - `@InjectMocks`와 함께 순수 단위 테스트에서 사용
> - Spring 빈 자동 주입(`@Autowired`) 불가
>
> **@MockBean (Spring Test)**:
> - Spring 컨텍스트에 Mock 객체를 **빈으로 등록**한다
> - `@WebMvcTest`나 `@SpringBootTest`의 컨텍스트 내 빈들이 이 Mock 빈을 `@Autowired`로 주입받을 수 있다
> - 사용하면 애플리케이션 컨텍스트가 재로딩될 수 있어 테스트 속도 저하 가능
>
> `@WebMvcTest`는 Controller를 로드하고, Controller가 의존하는 Service는 로드하지 않는다. 따라서 Controller에 Service를 주입하려면 **Spring 컨텍스트에 Mock 빈을 등록하는 `@MockBean`**이 필요하다. `@Mock`만 쓰면 Controller에 Service가 주입되지 않아 NullPointerException이 발생한다.
>
> ```java
> @WebMvcTest(UserController.class)
> class UserControllerTest {
>     @Autowired MockMvc mockMvc;
>
>     @MockBean  // ← Spring 컨텍스트에 Mock 빈 등록 (필수)
>     UserService userService;
>     // @Mock UserService userService; ← 이것만으론 Controller에 주입 안 됨
> }
> ```

---

**Q7. [AOP Proxy] Spring에서 JDK Dynamic Proxy와 CGLIB 프록시 중 어떤 것을 선택하는지 기준을 설명하라. Spring Boot의 기본값은 무엇인가?**

> [!hint]- 힌트
> 인터페이스 유무와 Spring Boot 버전을 생각해보자.

> [!answer]- 정답 보기
> **JDK Dynamic Proxy**:
> - **인터페이스를 구현한 클래스**에 적용
> - `java.lang.reflect.Proxy`로 인터페이스 기반 프록시 생성
> - Target이 반드시 인터페이스를 가져야 함
>
> **CGLIB**:
> - **인터페이스가 없는 클래스**에 적용
> - 바이트코드 조작으로 **클래스를 상속**하는 프록시 생성
> - `final` 클래스/메서드에는 적용 불가 (상속 불가)
>
> **Spring Boot 기본값**: Spring Boot 2.0부터 **CGLIB**이 기본값 (`spring.aop.proxy-target-class=true`). 인터페이스 유무와 관계없이 CGLIB 사용. 명시적으로 `false`로 설정하면 인터페이스 있을 때 JDK Dynamic Proxy 사용.
>
> | 상황 | 사용 프록시 |
> |---|---|
> | 인터페이스 있음 (Spring 기본) | JDK Dynamic Proxy |
> | 인터페이스 없음 | CGLIB |
> | Spring Boot 기본 | CGLIB (proxy-target-class=true) |
> | final 클래스 | 프록시 적용 불가 |

---

**Q8. [@ConfigurationProperties vs @Value] 두 어노테이션의 차이점과 각각 언제 사용하는 것이 적합한지 설명하라.**

> [!answer]- 정답 보기
> **@Value**:
> - 개별 프로퍼티를 하나씩 주입
> - SpEL(Spring Expression Language) 지원
> - 타입 변환은 기본적으로 지원하지만 복잡한 타입(중첩 객체, List) 불편
> - Bean Validation 적용 불가
> - 리팩터링 시 문자열 키가 바뀌면 컴파일 에러 없이 런타임 에러
>
> ```java
> @Value("${app.mail.host}")
> private String host;  // 단순 값 주입에 적합
> ```
>
> **@ConfigurationProperties**:
> - 특정 prefix의 설정들을 클래스에 **그룹으로 바인딩**
> - 타입 안전 (IDE 자동 완성, 컴파일 타임 검증)
> - `@Validated`로 Bean Validation 적용 가능
> - 중첩 객체, List, Map 자연스럽게 바인딩
> - `spring-configuration-processor`로 IDE 메타데이터 생성 가능
>
> ```java
> @ConfigurationProperties(prefix = "app.mail")
> @Validated
> public class MailProperties {
>     @NotBlank private String host;
>     @Min(1) private int port;
>     private List<String> recipients;
> }
> ```
>
> **선택 기준**:
> - 단순 1~2개 값 주입 → `@Value`
> - 관련 설정 3개 이상, 타입 안전 필요, 재사용 → `@ConfigurationProperties`

---

**Q9. [WebFlux] Spring WebFlux의 `Mono<T>`와 `Flux<T>`의 차이를 설명하고, `Mono.empty()`와 `Mono.just(null)`의 차이도 설명하라.**

> [!hint]- 힌트
> Reactive Streams의 Publisher 관점에서 발행하는 아이템 수를 생각해보자.

> [!answer]- 정답 보기
> **Mono<T>**:
> - 0 또는 1개의 데이터를 비동기로 발행하는 Publisher
> - 단건 조회, 생성, 수정 등에 사용
> - `Optional`의 리액티브 버전으로 생각할 수 있다
>
> **Flux<T>**:
> - 0 ~ N개(무한대 포함)의 데이터를 비동기로 발행하는 Publisher
> - 컬렉션 조회, 스트리밍 데이터에 사용
>
> ```java
> Mono<String> singleItem = Mono.just("hello");  // 1개 발행 후 완료
> Flux<String> multiItems = Flux.just("a","b","c");  // 3개 발행 후 완료
> Flux<Long> infinite = Flux.interval(Duration.ofSeconds(1)); // 무한 발행
> ```
>
> **Mono.empty() vs Mono.just(null)**:
> - `Mono.empty()`: 데이터 없이 즉시 완료 신호(onComplete) 발행. 구독자는 데이터를 받지 못함. Optional.empty()에 해당.
> - `Mono.just(null)`: **NullPointerException** 발생. Project Reactor는 null 값 발행을 허용하지 않음.
>
> ```java
> Mono.empty()          // onComplete (데이터 없음)
> Mono.just(null)       // NullPointerException
> Mono.justOrEmpty(null) // Mono.empty()와 동일하게 동작 (null 안전)
> ```

---

**Q10. [@DataJpaTest] @DataJpaTest 어노테이션 사용 시 기본 동작을 설명하라. 어떤 빈들이 로드되고, DB는 어떻게 설정되며, 트랜잭션은 어떻게 처리되는가?**

> [!answer]- 정답 보기
> **로드되는 빈**:
> - JPA 관련 빈만 로드: `@Repository`, `EntityManager`, `DataSource`, `JpaTransactionManager`, Hibernate 관련 설정
> - `@Service`, `@Controller`, `@Component`(일반) 등은 **로드되지 않음**
> - `TestEntityManager` 빈 자동 등록 (테스트용 EntityManager wrapper)
>
> **데이터베이스**:
> - 기본적으로 **H2 인메모리 DB** 자동 사용
> - 실제 `application.yml`의 datasource 설정 무시
> - 실제 DB 사용하려면 `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)` 추가
>
> **트랜잭션**:
> - 각 테스트 메서드에 `@Transactional`이 자동 적용됨
> - 테스트 완료 후 **자동 롤백** → DB 상태가 테스트 간 격리됨
>
> **Hibernate DDL**:
> - `spring.jpa.hibernate.ddl-auto=create-drop` 자동 적용 → 테스트 시작 시 스키마 생성, 종료 시 삭제
>
> ```java
> @DataJpaTest
> class UserRepositoryTest {
>     @Autowired UserRepository userRepository; // Repository는 로드됨
>     @Autowired TestEntityManager em;           // 테스트용 EM
>     // @Autowired UserService userService;    // 로드 안 됨 → 에러
> }
> ```

---

## Related Concepts

- [[01-Spring-Web-MVC]] — @Controller, @RestController, MockMvc
- [[02-Spring-Data-JPA]] — @Transactional, N+1, @DataJpaTest
- [[03-Spring-Config-Testing]] — @MockBean, @SpringBootTest, Profile
- [[04-Spring-REST-Messaging]] — WebClient, Mono, Flux
- [[05-Spring-AOP]] — 프록시, Self-Invocation, CGLIB
