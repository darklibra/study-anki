---
tags:
  - spring
  - rest-api
  - webclient
  - resttemplate
  - webflux
  - messaging
  - rabbitmq
  - kafka
  - jms
  - openapi
source_pdf: Spring기초
part: 12
keywords:
  - RestController
  - ResponseEntity
  - HttpStatus
  - WebClient
  - RestTemplate
  - Mono
  - Flux
  - JmsTemplate
  - AmqpTemplate
  - RabbitListener
  - KafkaTemplate
  - OpenAPI
  - Swagger
---

# Spring REST & Messaging

## 개요

Spring은 REST API 개발을 위한 동기(RestTemplate) 및 비동기/리액티브(WebClient) HTTP 클라이언트를 제공하고, JMS, AMQP(RabbitMQ), Kafka 등 다양한 메시징 시스템과 통합된다.

---

## REST Controller

### ResponseEntity — HTTP 응답 완전 제어

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
        return userService.findById(id)
            .map(user -> ResponseEntity.ok(user))               // 200 OK
            .orElse(ResponseEntity.notFound().build());         // 404 Not Found
    }

    @PostMapping
    public ResponseEntity<UserResponse> createUser(
            @RequestBody @Valid UserCreateRequest req) {
        UserResponse created = userService.create(req);
        URI location = URI.create("/api/users/" + created.getId());
        return ResponseEntity
            .created(location)                                   // 201 Created
            .body(created);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.delete(id);
        return ResponseEntity.noContent().build();               // 204 No Content
    }
}
```

### 주요 HttpStatus 코드

| 코드 | 이름 | 사용 상황 |
|------|------|---------|
| 200 | OK | 일반 성공 조회 |
| 201 | Created | 리소스 생성 성공 |
| 204 | No Content | 삭제 성공, 응답 바디 없음 |
| 400 | Bad Request | 잘못된 요청 (유효성 검증 실패) |
| 401 | Unauthorized | 인증 필요 |
| 403 | Forbidden | 권한 없음 |
| 404 | Not Found | 리소스 없음 |
| 409 | Conflict | 중복 리소스 등 충돌 |
| 500 | Internal Server Error | 서버 내부 오류 |

---

## REST 예외 처리

### @ControllerAdvice + ProblemDetail (RFC 9457, Spring 6+)

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // Spring 6+ ProblemDetail (RFC 9457 표준)
    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex,
                                        HttpServletRequest request) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Resource Not Found");
        pd.setType(URI.create("https://api.example.com/errors/not-found"));
        pd.setProperty("timestamp", Instant.now());
        return pd;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        pd.setTitle("Validation Failed");
        Map<String, String> errors = ex.getBindingResult()
            .getFieldErrors().stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                FieldError::getDefaultMessage));
        pd.setProperty("errors", errors);
        return pd;
    }
}
```

```json
// ProblemDetail 응답 예시
{
  "type": "https://api.example.com/errors/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "사용자를 찾을 수 없습니다: 999",
  "instance": "/api/users/999",
  "timestamp": "2024-01-01T00:00:00Z"
}
```

---

## HTTP 클라이언트: RestTemplate vs WebClient

### RestTemplate (동기, Blocking)

```java
@Service
public class ExternalApiService {

    private final RestTemplate restTemplate;

    public ExternalApiService(RestTemplateBuilder builder) {
        this.restTemplate = builder
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(10))
            .build();
    }

    // GET — 응답 바디를 객체로 바로 받기
    public UserDto getUser(Long id) {
        return restTemplate.getForObject(
            "https://api.example.com/users/{id}",
            UserDto.class,
            id);
    }

    // GET — 헤더, 상태코드 포함
    public ResponseEntity<UserDto> getUserWithStatus(Long id) {
        return restTemplate.getForEntity(
            "https://api.example.com/users/{id}",
            UserDto.class,
            id);
    }

    // POST
    public UserDto createUser(UserCreateDto request) {
        return restTemplate.postForObject(
            "https://api.example.com/users",
            request,
            UserDto.class);
    }

    // exchange — 완전한 제어 (헤더 커스텀, 제네릭 등)
    public List<UserDto> getUserList() {
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth("access-token");
        HttpEntity<Void> entity = new HttpEntity<>(headers);

        ResponseEntity<List<UserDto>> response = restTemplate.exchange(
            "https://api.example.com/users",
            HttpMethod.GET,
            entity,
            new ParameterizedTypeReference<List<UserDto>>() {});

        return response.getBody();
    }
}
```

### WebClient (비동기, Non-Blocking, Reactive)

```java
@Service
public class ReactiveApiService {

    private final WebClient webClient;

    public ReactiveApiService(WebClient.Builder builder) {
        this.webClient = builder
            .baseUrl("https://api.example.com")
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
            .build();
    }

    // 단일 객체 조회 → Mono<T>
    public Mono<UserDto> getUser(Long id) {
        return webClient.get()
            .uri("/users/{id}", id)
            .retrieve()
            .onStatus(HttpStatusCode::is4xxClientError,
                response -> response.bodyToMono(String.class)
                    .flatMap(body -> Mono.error(new NotFoundException(body))))
            .bodyToMono(UserDto.class);
    }

    // 컬렉션 조회 → Flux<T>
    public Flux<UserDto> getAllUsers() {
        return webClient.get()
            .uri("/users")
            .retrieve()
            .bodyToFlux(UserDto.class);
    }

    // POST with body
    public Mono<UserDto> createUser(UserCreateDto request) {
        return webClient.post()
            .uri("/users")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(UserDto.class);
    }
}
```

### RestTemplate vs WebClient 비교

| 항목 | RestTemplate | WebClient |
|------|-------------|-----------|
| 방식 | 동기, Blocking | 비동기, Non-Blocking |
| 스레드 모델 | 요청당 스레드 점유 | 이벤트 루프 (Netty) |
| 반환 타입 | 직접 객체 | Mono<T>, Flux<T> |
| 에러 처리 | 예외 throw | onStatus, onError 연산자 |
| Spring Boot 3 상태 | Deprecated (유지보수) | 권장 |
| 학습 곡선 | 낮음 | 높음 (리액티브 개념 필요) |
| 적합한 상황 | 단순 동기 API 호출 | 고성능, 스트리밍, MSA |

```
요청 처리 흐름 비교

[RestTemplate - Blocking]
  Thread-1: 요청 전송 ─────────────────────────── 응답 수신 ─── 처리
              (응답 대기 중 Thread-1은 BLOCKED 상태)

[WebClient - Non-Blocking]
  Thread-1: 요청 전송 → 즉시 반환 → 다른 요청 처리 가능
                                ↓ (응답 도착 이벤트)
  Thread-2(이벤트루프): 응답 처리 → 구독자에게 데이터 전달
```

---

## Spring WebFlux

### Mono vs Flux

| 타입 | 의미 | 사용 상황 |
|------|------|---------|
| `Mono<T>` | 0 또는 1개의 데이터 발행 | 단건 조회, 생성, 수정, 삭제 |
| `Flux<T>` | 0 ~ N개의 데이터 발행 | 목록 조회, 스트리밍 |

```java
// Mono 예시
Mono<String> mono = Mono.just("hello");
Mono<String> empty = Mono.empty();
Mono<String> error = Mono.error(new RuntimeException("error"));

// Flux 예시
Flux<Integer> flux = Flux.just(1, 2, 3, 4, 5);
Flux<String> fromList = Flux.fromIterable(List.of("a", "b", "c"));

// 연산자
Mono<String> result = Mono.just("hello")
    .map(String::toUpperCase)           // 변환
    .filter(s -> s.startsWith("H"))     // 필터
    .defaultIfEmpty("DEFAULT")          // 비어있으면 기본값
    .doOnNext(s -> log.info("값: {}", s)) // 사이드이펙트
    .subscribeOn(Schedulers.boundedElastic()); // 스케줄러
```

### 리액티브 vs 서블릿 스택

```
서블릿 스택 (Spring MVC)              리액티브 스택 (Spring WebFlux)
─────────────────────────────         ─────────────────────────────
Spring MVC                            Spring WebFlux
     │                                     │
Servlet API                          Reactive Streams API
     │                                     │
Tomcat, Jetty, Undertow              Netty, Undertow, Servlet 3.1+
     │                                     │
Thread-per-request model             Event loop model
     │                                     │
JDBC, Spring Data JPA                R2DBC, Spring Data Reactive
```

> [!tip] WebFlux 도입 기준
> - CPU-bound 작업보다 **I/O-bound** 작업이 많은 경우에 효과적
> - 기존 서블릿 기반 코드베이스(JPA, Spring MVC)와 혼용은 어렵다
> - 팀의 리액티브 프로그래밍 이해도 고려 필요

---

## Messaging

### JMS (Java Message Service)

```java
// 의존성: spring-boot-starter-activemq

// 메시지 전송
@Service
public class OrderMessageProducer {
    private final JmsTemplate jmsTemplate;

    public void sendOrder(OrderEvent event) {
        jmsTemplate.convertAndSend("order.queue", event);
    }
}

// 메시지 수신
@Component
public class OrderMessageConsumer {
    @JmsListener(destination = "order.queue")
    public void handleOrder(OrderEvent event) {
        log.info("주문 수신: {}", event.getOrderId());
        orderService.process(event);
    }
}
```

Queue vs Topic:
- `Queue` (P2P): 메시지를 **하나의 컨슈머**가 처리
- `Topic` (Pub/Sub): 메시지를 **모든 구독자**가 수신

### RabbitMQ + AMQP

```java
// 의존성: spring-boot-starter-amqp

// 메시지 전송
@Service
public class RabbitProducer {
    private final AmqpTemplate amqpTemplate;

    public void send(String routingKey, Object message) {
        amqpTemplate.convertAndSend("my.exchange", routingKey, message);
    }
}

// 메시지 수신
@Component
public class RabbitConsumer {
    @RabbitListener(queues = "my.queue")
    public void handleMessage(OrderEvent event) {
        log.info("AMQP 메시지 수신: {}", event);
    }
}

// Exchange 설정
@Configuration
public class RabbitConfig {
    @Bean
    public TopicExchange myExchange() {
        return new TopicExchange("my.exchange");
    }

    @Bean
    public Queue myQueue() {
        return new Queue("my.queue", true);  // durable=true
    }

    @Bean
    public Binding binding(Queue myQueue, TopicExchange myExchange) {
        return BindingBuilder.bind(myQueue)
                             .to(myExchange)
                             .with("order.#");  // order.로 시작하는 모든 라우팅 키
    }
}
```

### Exchange 유형

| Exchange 유형 | 라우팅 방식 | 사용 사례 |
|--------------|-----------|---------|
| `Direct` | 정확한 라우팅 키 일치 | 특정 서비스로 직접 전달 |
| `Fanout` | 라우팅 키 무시, 모든 큐에 브로드캐스트 | 이벤트 브로드캐스트 |
| `Topic` | 패턴 매칭 (`*`: 단어 1개, `#`: 0개 이상) | 유연한 라우팅 |
| `Headers` | 메시지 헤더 속성 기반 | 복잡한 라우팅 조건 |

### Spring Kafka (개요)

```java
// 의존성: spring-kafka

// 메시지 전송
@Service
public class KafkaProducer {
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public void send(String topic, Object payload) {
        kafkaTemplate.send(topic, payload);
    }
}

// 메시지 수신
@Component
public class KafkaConsumer {
    @KafkaListener(topics = "orders", groupId = "order-service")
    public void consume(OrderEvent event,
                        @Header(KafkaHeaders.RECEIVED_PARTITION) int partition) {
        log.info("Kafka 메시지 수신 (파티션: {}): {}", partition, event);
    }
}
```

### 메시징 시스템 비교

| 항목 | JMS (ActiveMQ) | AMQP (RabbitMQ) | Kafka |
|------|---------------|-----------------|-------|
| 프로토콜 | JMS API | AMQP | Kafka 프로토콜 |
| 메시지 순서 | 큐 단위 보장 | 큐 단위 보장 | 파티션 단위 보장 |
| 메시지 보존 | 소비 후 삭제 | 소비 후 삭제 | 설정 기간 보존 (재소비 가능) |
| 처리량 | 중간 | 중간~높음 | 매우 높음 |
| 라우팅 | 기본 | 고급 (Exchange) | 파티션 기반 |
| 주 사용 사례 | 엔터프라이즈 MQ | MSA 이벤트 버스 | 대용량 스트리밍, 이벤트 소싱 |

---

## OpenAPI / Swagger (springdoc-openapi)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.x.x</version>
</dependency>
```

```java
@RestController
@RequestMapping("/api/users")
@Tag(name = "User", description = "사용자 관리 API")
public class UserController {

    @Operation(summary = "사용자 조회", description = "ID로 사용자를 조회합니다")
    @ApiResponse(responseCode = "200", description = "조회 성공",
                 content = @Content(schema = @Schema(implementation = UserResponse.class)))
    @ApiResponse(responseCode = "404", description = "사용자 없음")
    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(
            @Parameter(description = "사용자 ID", required = true)
            @PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }
}

// DTO에 스키마 설명 추가
public class UserResponse {
    @Schema(description = "사용자 ID", example = "1")
    private Long id;

    @Schema(description = "사용자 이름", example = "홍길동")
    private String name;
}
```

```yaml
# application.yml
springdoc:
  swagger-ui:
    path: /swagger-ui.html
  api-docs:
    path: /v3/api-docs
```

Swagger UI 접근: `http://localhost:8080/swagger-ui.html`

---

## Related Concepts

- [[01-Spring-Web-MVC]] — @RestController, ResponseEntity
- [[02-Spring-Data-JPA]] — Repository, 데이터 접근
- [[03-Spring-Config-Testing]] — TestRestTemplate, 통합 테스트
- [[05-Spring-AOP]] — AOP, 공통 관심사
