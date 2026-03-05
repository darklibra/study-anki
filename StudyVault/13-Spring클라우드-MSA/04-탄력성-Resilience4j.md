---
tags:
  - spring-cloud
  - resilience4j
  - circuit-breaker
  - fault-tolerance
  - msa
chapter: 13-04
source: "스프링으로 하는 마이크로서비스 구축"
created: 2026-03-05
---

# 04. 탄력성 패턴 & Resilience4j

## 왜 탄력성 패턴이 필요한가?

> [!warning] MSA 연쇄 장애 (Cascading Failure)
> ```
> Client → A → B → C (응답 지연 발생!)
>               ↑
>          스레드 블로킹
>          스레드 소진
>          A 서비스도 마비
>          Client까지 영향
> ```
> 하나의 서비스 장애가 전체 시스템으로 전파되는 것을 막아야 합니다.

Resilience4j는 Netflix Hystrix의 후계자로, Java 8+ 함수형 프로그래밍을 지원하는 경량 탄력성 라이브러리입니다.

---

## Resilience4j 핵심 5가지 패턴

```
┌─────────────────────────────────────────────────────────┐
│              요청 처리 파이프라인 (적용 순서)               │
│                                                         │
│  요청 ──▶ Bulkhead ──▶ TimeLimiter ──▶ CircuitBreaker   │
│                                              │           │
│                                        ──▶ Retry ──▶    │
│                                              │           │
│                                        ──▶ RateLimiter  │
│                                              │           │
│                                           실제 서비스     │
└─────────────────────────────────────────────────────────┘
```

> [!important] 적용 우선순위 (데코레이터 체인)
> `Bulkhead > TimeLimiter > CircuitBreaker > Retry > RateLimiter`
> 이 순서로 감싸지며, 바깥쪽부터 먼저 실행됩니다.

---

## 1. Circuit Breaker (서킷 브레이커)

### 상태 전이 다이어그램

```
                  실패율 >= 임계치
    ┌─────────────────────────────────────────┐
    │                                         ▼
┌───┴───┐                               ┌─────────┐
│ CLOSED │  ◀──────────────────────────  │  OPEN   │
│(정상)  │      waitDuration 경과 후      │(차단)   │
│       │      HALF-OPEN 거쳐 성공         └────┬────┘
└───────┘                                      │
    ▲                                waitDuration 경과
    │                                          │
    │    성공                            ┌─────▼─────┐
    └────────────────────────────────────│ HALF-OPEN │
                                    실패  │  (탐색)   │
                               ┌─────────└───────────┘
                               ▼
                          다시 OPEN
```

| 상태 | 동작 | 전환 조건 |
|------|------|----------|
| **CLOSED** (닫힘) | 정상 요청 처리 | 실패율 >= `failureRateThreshold` → OPEN |
| **OPEN** (열림) | 즉시 예외 발생 (fast fail) | `waitDurationInOpenState` 경과 → HALF-OPEN |
| **HALF-OPEN** (반열림) | 제한된 요청 허용 (`permittedCallsInHalfOpen`) | 성공 → CLOSED, 실패 → OPEN |

### 설정 및 코드

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      product:
        slidingWindowType: COUNT_BASED         # COUNT_BASED 또는 TIME_BASED
        slidingWindowSize: 5                   # 최근 5번의 호출 기준
        failureRateThreshold: 50               # 50% 실패 시 OPEN
        waitDurationInOpenState: 10000         # OPEN 유지 10초
        permittedNumberOfCallsInHalfOpenState: 3  # HALF-OPEN 시 3번 허용
        automaticTransitionFromOpenToHalfOpenEnabled: true
        registerHealthIndicator: true          # Actuator 헬스 등록
        recordExceptions:
          - org.springframework.web.client.HttpServerErrorException
          - java.io.IOException
        ignoreExceptions:
          - com.example.BusinessException      # 이 예외는 실패로 카운트 안 함
```

```java
@Service
public class ProductCompositeService {

    // 어노테이션 방식
    @CircuitBreaker(name = "product", fallbackMethod = "getProductFallback")
    public Product getProduct(int productId) {
        return restTemplate.getForObject(
            "http://product-service/product/" + productId, Product.class);
    }

    // fallbackMethod: 파라미터 + Throwable 추가
    public Product getProductFallback(int productId, Throwable t) {
        log.warn("Circuit breaker fallback for productId: {}, error: {}",
                 productId, t.getMessage());
        return new Product(productId, "Fallback Product", 0, "N/A");
    }
}
```

```java
// 프로그래밍 방식 (함수형)
CircuitBreaker circuitBreaker = circuitBreakerRegistry.circuitBreaker("product");

Supplier<Product> decoratedSupplier = CircuitBreaker
    .decorateSupplier(circuitBreaker, () -> getProductFromService(productId));

Product result = Try.ofSupplier(decoratedSupplier)
    .recover(CallNotPermittedException.class, ex -> getFallbackProduct(productId))
    .get();
```

---

## 2. Retry (재시도)

### 동작 원리

```
최초 요청 ──▶ [실패] ──▶ wait(waitDuration) ──▶ 재시도 1 ──▶ [실패]
                                                 ──▶ wait ──▶ 재시도 2 ──▶ [성공!]
                                                              또는 [실패] → fallback
```

```yaml
# application.yml
resilience4j:
  retry:
    instances:
      product:
        maxAttempts: 3                         # 최대 3회 시도 (최초 1 + 재시도 2)
        waitDuration: 500ms                    # 재시도 간격 500ms
        enableExponentialBackoff: true         # 지수 백오프 활성화
        exponentialBackoffMultiplier: 2        # 500 → 1000 → 2000ms
        retryExceptions:
          - org.springframework.web.client.HttpServerErrorException
          - java.net.ConnectException
        ignoreExceptions:
          - com.example.BadRequestException    # 재시도 불필요한 예외
```

```java
@Service
public class ProductService {

    @Retry(name = "product", fallbackMethod = "getProductFallback")
    @CircuitBreaker(name = "product", fallbackMethod = "getProductFallback")
    public Product getProduct(int productId) {
        return restTemplate.getForObject(
            "http://product-service/product/" + productId, Product.class);
    }

    // Retry + CircuitBreaker 동시 사용 시 fallback 파라미터
    public Product getProductFallback(int productId, Exception e) {
        return new Product(productId, "Cached Product", 0, "N/A");
    }
}
```

> [!warning] Retry + CircuitBreaker 조합 주의
> Retry는 CircuitBreaker **외부**에서 동작합니다.  
> 3번 재시도 × 5번 CircuitBreaker 윈도우 = 최대 15번 실제 호출이 발생할 수 있습니다.

---

## 3. Rate Limiter (속도 제한)

### 동작 원리

```
┌────────────────────────────────┐
│      Rate Limiter 버킷          │
│                                │
│  [토큰] [토큰] [토큰] ... [토큰]  │  ← limitForPeriod: 10개
│                                │
│  ↑ limitRefreshPeriod마다 채워짐 │  ← limitRefreshPeriod: 1s
└────────────────────────────────┘
    요청이 들어오면 토큰 소비
    토큰 없으면 → timeoutDuration 대기 → 없으면 RequestNotPermitted 예외
```

```yaml
resilience4j:
  ratelimiter:
    instances:
      product:
        limitForPeriod: 10          # 주기당 최대 10개 요청
        limitRefreshPeriod: 1s      # 1초마다 토큰 리필
        timeoutDuration: 500ms      # 토큰 대기 최대 500ms
```

```java
@GetMapping("/product/{productId}")
@RateLimiter(name = "product", fallbackMethod = "rateLimitFallback")
public Product getProduct(@PathVariable int productId) {
    return productService.getProduct(productId);
}

public Product rateLimitFallback(int productId, RequestNotPermitted e) {
    throw new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS,
        "Too many requests. Please try again later.");
}
```

---

## 4. Time Limiter (타임아웃)

```yaml
resilience4j:
  timelimiter:
    instances:
      product:
        timeoutDuration: 2s         # 2초 이내 응답 없으면 TimeoutException
        cancelRunningFuture: true   # 타임아웃 시 실행 중인 작업 취소
```

```java
// CompletableFuture 또는 Flux/Mono와 함께 사용
@TimeLimiter(name = "product")
@CircuitBreaker(name = "product", fallbackMethod = "fallback")
public CompletableFuture<Product> getProductAsync(int productId) {
    return CompletableFuture.supplyAsync(() ->
        restTemplate.getForObject("http://product-service/product/" + productId,
                                  Product.class));
}

public CompletableFuture<Product> fallback(int productId, Throwable t) {
    return CompletableFuture.completedFuture(new Product(productId, "Fallback", 0, "N/A"));
}
```

> [!tip] TimeLimiter + CircuitBreaker
> TimeLimiter는 `CompletableFuture`나 리액티브 스트림과 함께 사용해야 효과적입니다.  
> 블로킹 코드에서는 `@Timeout` (Spring) 또는 별도 타임아웃 설정을 사용하세요.

---

## 5. Bulkhead (격벽)

> [!important] Bulkhead 패턴
> 선박의 격벽처럼, 특정 서비스 호출이 시스템 전체 스레드를 점유하지 못하도록 **동시 호출 수를 제한**합니다.

### Semaphore Bulkhead vs ThreadPool Bulkhead

```
Semaphore Bulkhead:
호출 스레드 그대로 사용, 동시 접근 수만 제한
Thread-1 ──[허용]──▶ Service
Thread-2 ──[허용]──▶ Service
Thread-3 ──[대기]... (maxConcurrentCalls 초과)
Thread-4 ──[거부] BulkheadFullException

ThreadPool Bulkhead:
별도 스레드 풀에서 실행, 비동기 처리
Thread-1 ──▶ [Pool Thread 1] ──▶ Service
Thread-2 ──▶ [Pool Thread 2] ──▶ Service
Thread-3 ──▶ [Queue] 대기
Thread-4 ──▶ [거부] BulkheadFullException (큐도 꽉 찬 경우)
```

```yaml
resilience4j:
  bulkhead:
    instances:
      product:
        maxConcurrentCalls: 10        # 동시 최대 10개 호출
        maxWaitDuration: 10ms         # 허용 대기 시간

  thread-pool-bulkhead:
    instances:
      review:
        maxThreadPoolSize: 4          # 스레드 풀 크기
        coreThreadPoolSize: 2
        queueCapacity: 2              # 대기 큐 크기
        keepAliveDuration: 20ms
```

```java
// Semaphore Bulkhead (기본)
@Bulkhead(name = "product", type = Bulkhead.Type.SEMAPHORE,
          fallbackMethod = "bulkheadFallback")
public Product getProduct(int productId) { ... }

// ThreadPool Bulkhead (비동기)
@Bulkhead(name = "review", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<List<Review>> getReviews(int productId) { ... }
```

---

## 모니터링: Actuator 연동

```yaml
management:
  health:
    circuitbreakers:
      enabled: true
  endpoint:
    health:
      show-details: always
  endpoints:
    web:
      exposure:
        include: health,circuitbreakers,circuitbreakerevents,retries
```

```bash
# Circuit Breaker 상태 확인
GET /actuator/health

# 응답 예시
{
  "status": "UP",
  "components": {
    "circuitBreakers": {
      "status": "UP",
      "details": {
        "product": {
          "status": "CIRCUIT_CLOSED",
          "details": {
            "failureRate": "20.0%",
            "bufferedCalls": 5,
            "failedCalls": 1
          }
        }
      }
    }
  }
}
```

---

## Resilience4j vs Hystrix 비교

| 항목 | Resilience4j | Netflix Hystrix |
|------|-------------|-----------------|
| **유지 관리** | 활발히 유지 | Maintenance 상태 (2018년 중단) |
| **Java 버전** | Java 8+, 함수형 | Java 6 호환 |
| **스레드 모델** | 경량 (기본 세마포어) | 스레드 풀 기반 |
| **리액티브** | RxJava, Project Reactor 지원 | RxJava만 지원 |
| **패턴 수** | 5가지 독립 패턴 | 주로 Circuit Breaker |
| **의존성** | Vavr만 필요 (경량) | 무거운 의존성 |
| **설정** | 세밀한 인스턴스별 설정 | 상대적으로 단순 |
| **Spring Boot** | spring-cloud-circuitbreaker-resilience4j | spring-cloud-starter-netflix-hystrix |

---

## 전체 구성 예시

```java
// 권장 어노테이션 조합 (적용 순서 고려)
@Service
public class ProductCompositeService {

    @Bulkhead(name = "product-composite", type = Bulkhead.Type.SEMAPHORE)
    @TimeLimiter(name = "product-composite")
    @CircuitBreaker(name = "product-composite", fallbackMethod = "fallback")
    @Retry(name = "product-composite")
    @RateLimiter(name = "product-composite")
    public CompletableFuture<ProductAggregate> getProductAggregate(int productId) {
        return CompletableFuture.supplyAsync(() -> {
            Product product = getProduct(productId);
            List<Review> reviews = getReviews(productId);
            List<Recommendation> recs = getRecommendations(productId);
            return createAggregate(product, reviews, recs);
        });
    }

    public CompletableFuture<ProductAggregate> fallback(
            int productId, Throwable t) {
        log.warn("Fallback for productId: {}, cause: {}", productId, t.getMessage());
        return CompletableFuture.completedFuture(
            new ProductAggregate(productId, "Fallback", emptyList(), emptyList()));
    }
}
```

---

## 관련 개념

- [[01-MSA-기초-SpringBoot|MSA 기초 & Spring Boot]]
- [[02-서비스디스커버리-Eureka|서비스 디스커버리 - Eureka]]
- [[03-게이트웨이-구성관리|API 게이트웨이 (Gateway CircuitBreaker Filter)]]
- [[05-분산추적-Docker-K8s|분산 추적 (장애 추적)]]
- [[08-소프트웨어아키텍처/02-분산시스템-패턴|분산 시스템 패턴]]
