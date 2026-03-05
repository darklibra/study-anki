---
tags:
  - spring
  - configuration
  - testing
  - profiles
  - mockmvc
  - springboottest
  - autoconfiguration
source_pdf: Spring기초
part: 12
keywords:
  - application.properties
  - application.yml
  - ConfigurationProperties
  - PropertySource
  - Profile
  - AutoConfiguration
  - SpringBootTest
  - WebMvcTest
  - DataJpaTest
  - MockBean
  - MockMvc
  - TestRestTemplate
---

# Spring Configuration & Testing

## 개요

Spring Boot의 설정 시스템은 여러 PropertySource에서 값을 읽어 빈에 주입한다. 테스트는 컨텍스트 로딩 범위에 따라 `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`로 나뉜다.

---

## 프로퍼티 파일: .properties vs .yml

### application.properties

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
app.mail.host=smtp.example.com
app.mail.port=587
app.mail.enabled=true
```

### application.yml

```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: secret
app:
  mail:
    host: smtp.example.com
    port: 587
    enabled: true
```

> [!tip] .properties vs .yml
> - `.yml`은 계층 구조를 표현하기 좋고 중복 키 접두사가 없어 간결
> - 둘 다 있으면 `.properties`가 `.yml`보다 우선 (같은 위치 기준)
> - 멀티 Document(---) 지원은 `.yml`만 가능

---

## @Value — 개별 프로퍼티 주입

```java
@Component
public class MailSender {

    @Value("${app.mail.host}")
    private String host;

    @Value("${app.mail.port:25}")      // 기본값 지정
    private int port;

    @Value("${app.mail.enabled:false}")
    private boolean enabled;

    @Value("${APP_SECRET_KEY}")         // 환경변수도 가능
    private String secretKey;

    @Value("#{systemProperties['java.version']}")  // SpEL
    private String javaVersion;
}
```

---

## @ConfigurationProperties — 타입 안전한 바인딩

```yaml
# application.yml
app:
  mail:
    host: smtp.example.com
    port: 587
    enabled: true
    recipients:
      - admin@example.com
      - dev@example.com
```

```java
@Component
@ConfigurationProperties(prefix = "app.mail")  // 접두사 매핑
@Validated  // Bean Validation 적용 가능
public class MailProperties {

    @NotBlank
    private String host;

    @Min(1) @Max(65535)
    private int port;

    private boolean enabled;

    private List<String> recipients = new ArrayList<>();

    // getter/setter 또는 @ConstructorBinding (Spring Boot 3.x)
}

// 의존성 주입
@Service
public class MailService {
    private final MailProperties mailProperties;  // 타입 안전 접근

    public MailService(MailProperties mailProperties) {
        this.mailProperties = mailProperties;
    }
}
```

### @Value vs @ConfigurationProperties 비교

| 항목 | @Value | @ConfigurationProperties |
|------|--------|--------------------------|
| 바인딩 방식 | 단일 값 | 그룹(prefix) 바인딩 |
| 타입 안전성 | 낮음 (문자열 → 수동 변환) | 높음 (자동 타입 변환) |
| 리팩터링 | 취약 (문자열 키) | 강함 (IDE 자동 완성) |
| Bean Validation | 불가 | @Validated로 가능 |
| 중첩/컬렉션 | 불편 | 자연스러운 바인딩 |
| 메타데이터 생성 | 없음 | spring-configuration-processor로 생성 |
| 적합한 상황 | 단순 1~2개 값 | 관련 설정 그룹 |

---

## PropertySource 우선순위

```
높음 ─────────────────────────────────────────────────────────
 1. 커맨드라인 인수              java -jar app.jar --server.port=9090
 2. 시스템 환경변수             SERVER_PORT=9090
 3. JVM 시스템 프로퍼티         java -Dserver.port=9090 -jar app.jar
 4. 특정 Profile yml/properties  application-prod.yml
 5. application.yml / .properties  (클래스패스 기준)
 6. @PropertySource 파일
 7. 기본값 (@Value 기본값 등)
낮음 ─────────────────────────────────────────────────────────
```

```
CLI args
  │ (가장 높은 우선순위)
  ▼
환경 변수 (OS)
  │
  ▼
JVM 시스템 프로퍼티
  │
  ▼
application-{profile}.yml  ← 활성 프로파일 전용
  │
  ▼
application.yml  ← 공통 설정 (기본)
  │
  ▼
@PropertySource
  │
  ▼
기본값 / 코드 내 default
```

> [!important] 우선순위 실무 포인트
> - 운영 환경 비밀값(DB 비밀번호, API 키)은 **환경변수** 또는 **시크릿 매니저**로 주입
> - `application.yml`에는 절대 비밀 정보를 커밋하지 않는다
> - 커맨드라인 인수로 로컬 개발 시 포트 등 임시 오버라이드 가능

---

## Profile

### Profile 설정

```yaml
# application.yml — 공통 설정
spring:
  profiles:
    active: local   # 기본 활성 프로파일
app:
  name: MyApp

---
# application-local.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
  jpa:
    show-sql: true

---
# application-prod.yml
spring:
  datasource:
    url: jdbc:mysql://prod-db:3306/mydb
  jpa:
    show-sql: false
```

### @Profile 어노테이션

```java
@Configuration
@Profile("local")
public class LocalConfig {
    @Bean
    public DataSource h2DataSource() {
        return new EmbeddedDatabaseBuilder()
                   .setType(EmbeddedDatabaseType.H2)
                   .build();
    }
}

@Configuration
@Profile("!local")  // local이 아닐 때
public class ProdConfig {
    @Bean
    public DataSource prodDataSource() { ... }
}
```

### 여러 Profile 활성화

```bash
# 쉼표로 구분 (나중에 지정된 것이 앞 것을 오버라이드)
java -jar app.jar --spring.profiles.active=prod,cloud

# 환경변수
export SPRING_PROFILES_ACTIVE=prod,cloud
```

> [!warning] Profile 여러 개 활성 시 우선순위
> `spring.profiles.active=a,b`일 때, **나중에 지정된 `b`**의 설정이 `a`를 오버라이드한다.

---

## Spring Boot Auto-Configuration

```java
// @SpringBootApplication 내부
@EnableAutoConfiguration  // META-INF/spring/... 자동 설정 클래스 로딩
@ComponentScan
@SpringBootConfiguration

// 조건부 자동 설정 예시
@Configuration
@ConditionalOnClass(DataSource.class)        // DataSource 클래스가 클래스패스에 있을 때만
@ConditionalOnMissingBean(DataSource.class)  // 사용자가 직접 DataSource 빈을 정의 안 했을 때만
public class DataSourceAutoConfiguration {
    @Bean
    public DataSource dataSource() { ... }
}
```

| 조건 어노테이션 | 활성화 조건 |
|----------------|-----------|
| `@ConditionalOnClass` | 특정 클래스가 클래스패스에 존재 |
| `@ConditionalOnMissingClass` | 특정 클래스가 없을 때 |
| `@ConditionalOnBean` | 특정 빈이 컨텍스트에 존재 |
| `@ConditionalOnMissingBean` | 특정 빈이 없을 때 (사용자 커스텀 우선) |
| `@ConditionalOnProperty` | 특정 프로퍼티 값일 때 |
| `@ConditionalOnWebApplication` | 웹 애플리케이션일 때 |

---

## 테스트

### 슬라이스 테스트 비교

| 어노테이션 | 로딩 범위 | 자동 설정 | 적합한 테스트 |
|-----------|---------|---------|-------------|
| `@SpringBootTest` | 전체 애플리케이션 컨텍스트 | 모두 | 통합 테스트 |
| `@WebMvcTest` | Web Layer만 (Controller, Filter, MVC 설정) | MVC 관련만 | Controller 단위 테스트 |
| `@DataJpaTest` | JPA 관련 빈만 (Repository, Entity, DataSource) | JPA 관련만 | Repository 테스트 |
| `@JsonTest` | JSON 직렬화/역직렬화만 | Jackson 관련만 | DTO 직렬화 테스트 |
| `@RestClientTest` | RestTemplate/WebClient 테스트 | RestTemplate 관련 | 외부 API 클라이언트 테스트 |

### @SpringBootTest

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class OrderServiceIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void createOrder_shouldPersistAndReturn() {
        // 실제 DB, 실제 컨텍스트 사용
        OrderRequest req = new OrderRequest(1L, List.of(new ItemRequest(1L, 2)));
        ResponseEntity<OrderResponse> response =
            restTemplate.postForEntity("/api/orders", req, OrderResponse.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getId()).isNotNull();
    }
}
```

WebEnvironment 옵션:
- `RANDOM_PORT`: 실제 서블릿 컨테이너 (랜덤 포트)
- `DEFINED_PORT`: 실제 서블릿 컨테이너 (설정 포트)
- `MOCK`: 내장 MockMvc용 (기본)
- `NONE`: 웹 환경 없음

### @WebMvcTest

```java
@WebMvcTest(UserController.class)  // 특정 컨트롤러만 로드
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean  // Spring 컨텍스트에 Mock 빈 등록
    private UserService userService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void getUser_shouldReturn200() throws Exception {
        // given
        UserResponse dto = new UserResponse(1L, "홍길동", "hong@example.com");
        given(userService.findById(1L)).willReturn(dto);

        // when & then
        mockMvc.perform(get("/api/users/1")
                    .contentType(MediaType.APPLICATION_JSON))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.name").value("홍길동"))
               .andExpect(jsonPath("$.email").value("hong@example.com"))
               .andDo(print());  // 요청/응답 출력
    }

    @Test
    void createUser_withInvalidBody_shouldReturn400() throws Exception {
        UserCreateRequest req = new UserCreateRequest("", "invalid-email");

        mockMvc.perform(post("/api/users")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(req)))
               .andExpect(status().isBadRequest());
    }
}
```

### @DataJpaTest

```java
@DataJpaTest  // H2 인메모리 DB 자동 사용, @Transactional 기본 적용
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private TestEntityManager entityManager;  // 테스트용 EntityManager

    @Test
    void findByEmail_shouldReturnUser() {
        // given
        User user = new User("홍길동", "hong@example.com");
        entityManager.persistAndFlush(user);  // flush → DB 반영 후 캐시 clear

        // when
        Optional<User> found = userRepository.findByEmail("hong@example.com");

        // then
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("홍길동");
    }
}
```

> [!important] @DataJpaTest 기본 동작
> - JPA 관련 빈만 로드 (Repository, EntityManager, DataSource)
> - **H2 인메모리 DB** 자동 사용 (실제 DB 연결 안 함)
> - 각 테스트 메서드에 **@Transactional** 적용 → 테스트 후 자동 롤백
> - Service, Controller 빈은 **로드되지 않음**

### @MockBean vs @Mock

| 항목 | @MockBean (Spring) | @Mock (Mockito) |
|------|-------------------|-----------------|
| 위치 | Spring 컨텍스트에 등록 | JUnit/Mockito 컨텍스트만 |
| 사용 상황 | @SpringBootTest, @WebMvcTest | 순수 단위 테스트 |
| 의존성 주입 | @Autowired로 다른 빈에 자동 주입 | 수동 주입 (@InjectMocks) |
| 컨텍스트 재로딩 | 사용 시 컨텍스트 재로딩 발생 | 없음 |
| 속도 | 느림 (컨텍스트 포함) | 빠름 |

```java
// @Mock + @InjectMocks — 순수 단위 테스트
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks  // Mock들을 OrderService에 주입
    private OrderService orderService;

    @Test
    void createOrder_shouldCallRepository() {
        // given
        given(userRepository.findById(1L))
            .willReturn(Optional.of(new User("홍길동", "hong@example.com")));

        // when
        orderService.createOrder(1L, new OrderRequest());

        // then
        verify(orderRepository, times(1)).save(any(Order.class));
    }
}
```

### MockMvc 주요 패턴

```java
// perform: HTTP 요청 실행
mockMvc.perform(
    get("/api/users")
        .param("page", "0")
        .param("size", "10")
        .header("Authorization", "Bearer token123")
        .contentType(MediaType.APPLICATION_JSON)
)
// andExpect: 응답 검증
.andExpect(status().isOk())
.andExpect(header().string("Content-Type", containsString("application/json")))
.andExpect(jsonPath("$.content").isArray())
.andExpect(jsonPath("$.content.length()").value(5))
.andExpect(jsonPath("$.content[0].name").value("홍길동"))
// andReturn: 결과 객체로 변환
.andReturn();

// POST with body
mockMvc.perform(
    post("/api/users")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
            {
              "name": "홍길동",
              "email": "hong@example.com"
            }
            """)
)
.andExpect(status().isCreated())
.andExpect(jsonPath("$.id").exists());
```

### @Transactional in Tests

```java
@SpringBootTest
@Transactional  // 각 테스트 메서드 실행 후 자동 롤백
class UserServiceIntegrationTest {

    @Autowired
    private UserService userService;

    @Test
    void createUser_shouldPersist() {
        userService.create(new UserCreateRequest("홍길동", "hong@example.com"));
        // 테스트 종료 후 롤백 → DB 오염 없음
    }

    @Test
    @Rollback(false)  // 롤백 안 하고 실제 커밋 (예외적 상황)
    void createUser_shouldCommit() {
        userService.create(new UserCreateRequest("테스트", "test@example.com"));
    }
}
```

> [!warning] Profile 실무 주의사항
> - `application-prod.yml`에는 실제 DB URL, 비밀번호를 절대 커밋하지 않는다
> - CI/CD 파이프라인에서 환경변수로 주입하는 패턴을 사용한다
> - 테스트에는 `@ActiveProfiles("test")`를 명시해 테스트 전용 설정을 사용한다

---

## Related Concepts

- [[01-Spring-Web-MVC]] — @WebMvcTest, MockMvc
- [[02-Spring-Data-JPA]] — @DataJpaTest, Repository 테스트
- [[05-Spring-AOP]] — @Transactional, 프록시
