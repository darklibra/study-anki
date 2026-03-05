---
tags:
  - spring
  - aop
  - aspect
  - pointcut
  - advice
  - proxy
  - cglib
  - jdk-dynamic-proxy
source_pdf: Spring기초
part: 12
keywords:
  - Aspect
  - JoinPoint
  - Pointcut
  - Advice
  - Weaving
  - Before
  - After
  - Around
  - ProceedingJoinPoint
  - AspectJ
  - CGLIB
  - JDK Dynamic Proxy
  - Self Invocation
---

# Spring AOP

## 개요

AOP(Aspect-Oriented Programming)는 핵심 비즈니스 로직과 **횡단 관심사(Cross-Cutting Concerns)**를 분리하는 프로그래밍 패러다임이다. 트랜잭션, 로깅, 보안, 캐싱이 대표적인 횡단 관심사다.

```
[ 핵심 관심사 ]         [ 횡단 관심사 ]
  UserService      ←──   로깅
  OrderService     ←──   트랜잭션
  PaymentService   ←──   보안
  ItemService      ←──   캐싱
                         예외 처리

AOP 없이: 각 서비스마다 로깅/트랜잭션 코드 중복
AOP 사용: 횡단 관심사를 Aspect로 분리 → 핵심 로직 순수하게 유지
```

---

## AOP 핵심 용어

```
┌─────────────────────────────────────────────────────┐
│                   Aspect                            │
│  (트랜잭션 관리, 로깅 등 횡단 관심사 모듈)              │
│                                                     │
│  ┌──────────────┐    ┌────────────────────────────┐ │
│  │   Pointcut   │    │         Advice             │ │
│  │ (어디에 적용?)│    │ (무엇을 할 것인가?)          │ │
│  │              │    │ - @Before                  │ │
│  │ execution(   │    │ - @After                   │ │
│  │  * Service*. │    │ - @AfterReturning          │ │
│  │  *(..))      │    │ - @AfterThrowing           │ │
│  └──────────────┘    │ - @Around                  │ │
│         │            └────────────────────────────┘ │
│         ▼                         │                 │
│  ┌──────────────┐                 │                 │
│  │  JoinPoint   │◄────────────────┘                 │
│  │ (실제 적용점) │                                   │
│  │ - 메서드 실행 │                                   │
│  └──────────────┘                                   │
└─────────────────────────────────────────────────────┘

Weaving: Pointcut에 Advice를 적용하는 과정
Target:  Advice가 적용될 실제 객체 (핵심 로직)
Proxy:   Target을 감싸는 AOP 프록시 객체
```

| 용어 | 설명 |
|------|------|
| **Aspect** | 횡단 관심사를 모듈화한 클래스 (`@Aspect`) |
| **JoinPoint** | Advice가 적용될 수 있는 위치 (Spring AOP는 메서드 실행만) |
| **Pointcut** | JoinPoint 중 Advice를 실제 적용할 위치를 선별하는 표현식 |
| **Advice** | Pointcut에서 실행되는 실제 코드 (Before, After, Around 등) |
| **Weaving** | Aspect를 Target에 연결하는 과정 (Spring AOP는 런타임) |
| **Target** | AOP가 적용될 실제 비즈니스 로직 객체 |
| **Proxy** | Target을 감싸는 AOP 프록시 (JDK Dynamic Proxy / CGLIB) |

---

## Advice 종류

```java
@Aspect
@Component
public class LoggingAspect {

    // @Before: 메서드 실행 전
    @Before("execution(* com.example.service.*.*(..))")
    public void beforeMethod(JoinPoint joinPoint) {
        log.info("메서드 시작: {}", joinPoint.getSignature().getName());
        log.info("인수: {}", Arrays.toString(joinPoint.getArgs()));
    }

    // @After: 메서드 실행 후 (정상/예외 무관)
    @After("execution(* com.example.service.*.*(..))")
    public void afterMethod(JoinPoint joinPoint) {
        log.info("메서드 종료: {}", joinPoint.getSignature().getName());
    }

    // @AfterReturning: 정상 반환 후
    @AfterReturning(
        pointcut = "execution(* com.example.service.*.*(..))",
        returning = "result")
    public void afterReturning(JoinPoint joinPoint, Object result) {
        log.info("반환값: {}", result);
    }

    // @AfterThrowing: 예외 발생 후
    @AfterThrowing(
        pointcut = "execution(* com.example.service.*.*(..))",
        throwing = "ex")
    public void afterThrowing(JoinPoint joinPoint, Exception ex) {
        log.error("예외 발생 - 메서드: {}, 예외: {}",
                  joinPoint.getSignature().getName(), ex.getMessage());
    }

    // @Around: 메서드 실행 전후 모두 제어 (가장 강력)
    @Around("execution(* com.example.service.*.*(..))")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        log.info("시작: {}", joinPoint.getSignature().getName());
        try {
            Object result = joinPoint.proceed();  // 실제 메서드 실행
            log.info("성공: {}ms", System.currentTimeMillis() - start);
            return result;
        } catch (Exception e) {
            log.error("실패: {}", e.getMessage());
            throw e;
        }
    }
}
```

### Advice 실행 순서

```
메서드 호출
     │
     ▼
@Around (before proceed)
     │
     ▼
@Before
     │
     ▼
실제 메서드 실행
     │
     ├──── 정상 반환 ──────▶ @AfterReturning
     │                              │
     └──── 예외 발생 ──────▶ @AfterThrowing
                                    │
                              @After (항상 실행)
                                    │
                              @Around (after proceed)
```

---

## Pointcut 표현식

### execution() — 메서드 실행 기반

```
execution([접근제한자] 반환타입 [클래스명.]메서드명(파라미터) [throws 예외])

* : 임의의 단일 값
.. : 임의의 0개 이상 (패키지, 파라미터)
```

```java
// 패턴 예시
"execution(* com.example.service.UserService.createUser(..))"
// → UserService의 createUser 메서드 (파라미터 무관)

"execution(public * com.example.service.*.*(..))
// → service 패키지 내 모든 public 메서드

"execution(* com.example..service.*.*(..))"
// → com.example 하위 어떤 패키지든 service 패키지의 모든 메서드

"execution(* *(String, ..))"
// → 첫 번째 파라미터가 String인 모든 메서드

"execution(* com.example.service.*Service.*(..))"
// → Service로 끝나는 클래스의 모든 메서드
```

### within() — 타입 기반

```java
"within(com.example.service.*)"
// → service 패키지 내 모든 타입의 모든 메서드

"within(com.example..*)"
// → com.example 하위 모든 패키지
```

### @annotation() — 어노테이션 기반

```java
"@annotation(com.example.annotation.Loggable)"
// → @Loggable 어노테이션이 붙은 메서드

// 커스텀 어노테이션으로 선택적 AOP 적용
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable { }

@Around("@annotation(com.example.annotation.Loggable)")
public Object logAnnotated(ProceedingJoinPoint pjp) throws Throwable { ... }
```

### bean() — 빈 이름 기반

```java
"bean(userService)"          // userService 빈
"bean(*Service)"             // Service로 끝나는 모든 빈
```

### Pointcut 조합

```java
@Aspect
@Component
public class TransactionAspect {

    // Pointcut 재사용 정의
    @Pointcut("execution(* com.example.service..*(..))")
    private void serviceLayer() {}

    @Pointcut("@annotation(org.springframework.transaction.annotation.Transactional)")
    private void transactionalMethod() {}

    // AND / OR / NOT 조합
    @Around("serviceLayer() && !transactionalMethod()")
    public Object manualTransaction(ProceedingJoinPoint pjp) throws Throwable {
        // @Transactional이 없는 서비스 메서드에만 적용
        return pjp.proceed();
    }
}
```

---

## JoinPoint API

```java
@Before("execution(* com.example.service.*.*(..))")
public void logMethodInfo(JoinPoint joinPoint) {
    // 서명 정보
    MethodSignature sig = (MethodSignature) joinPoint.getSignature();
    String className = sig.getDeclaringTypeName();  // com.example.service.UserService
    String methodName = sig.getName();               // createUser
    Class<?> returnType = sig.getReturnType();       // UserDto

    // 실행 인수
    Object[] args = joinPoint.getArgs();             // [UserCreateRequest@1a2b3c]

    // Target 객체 (실제 빈)
    Object target = joinPoint.getTarget();           // UserService@4d5e6f

    // Proxy 객체
    Object proxy = joinPoint.getThis();
}
```

### ProceedingJoinPoint (@Around 전용)

```java
@Around("serviceLayer()")
public Object withRetry(ProceedingJoinPoint pjp) throws Throwable {
    int maxRetry = 3;
    Exception lastEx = null;

    for (int attempt = 1; attempt <= maxRetry; attempt++) {
        try {
            return pjp.proceed();              // 실제 메서드 실행
        } catch (TransientDataAccessException e) {
            lastEx = e;
            log.warn("재시도 {}/{}: {}", attempt, maxRetry, e.getMessage());
            Thread.sleep(1000L * attempt);
        }
    }
    throw lastEx;
}
```

---

## Spring AOP vs AspectJ

| 항목 | Spring AOP | AspectJ |
|------|-----------|---------|
| 위빙 시점 | 런타임 (프록시 기반) | 컴파일 타임 / 로드 타임 |
| 적용 범위 | Spring Bean의 메서드 실행만 | 모든 Java 코드 (생성자, 필드, 정적 메서드 등) |
| 의존성 | spring-aop, aspectjweaver | AspectJ 컴파일러 필요 |
| 성능 | 프록시 오버헤드 있음 | 바이트코드 직접 조작, 빠름 |
| 설정 복잡도 | 간단 | 복잡 |
| 자기 호출 | AOP 적용 안 됨 (한계) | 적용됨 |
| 적합한 상황 | 대부분의 Spring 애플리케이션 | 고성능, 복잡한 AOP 요구 |

---

## AOP 프록시: JDK Dynamic Proxy vs CGLIB

```
JDK Dynamic Proxy                    CGLIB
──────────────────                   ──────
인터페이스 기반                       클래스 상속 기반
java.lang.reflect.Proxy              바이트코드 생성 라이브러리

    <<interface>>                         UserService
     UserService                              ▲
         ▲                              (상속, final 불가)
    implements                        UserService$$EnhancerByCGLIB
  UserServiceImpl                     (CGLIB 생성 프록시 클래스)
         ▲
  (Proxy가 인터페이스 구현)
  $Proxy0 (JDK 프록시)
```

### 선택 기준

| 조건 | 사용 프록시 | 이유 |
|------|-----------|------|
| 인터페이스 있음 | JDK Dynamic Proxy (전통) | 인터페이스 기반 프록시 생성 |
| 인터페이스 없음 | CGLIB | 클래스 직접 상속 |
| `spring.aop.proxy-target-class=true` | CGLIB 강제 | 설정으로 강제 |
| **Spring Boot 기본** | **CGLIB** | Spring Boot 2.0+부터 기본값 |

```java
// CGLIB 사용 불가 케이스
public final class FinalClass { ... }  // final 클래스 — CGLIB 불가 (상속 불가)

public class MyService {
    private MyService() { ... }        // private 생성자 — CGLIB 불가
}
```

> [!warning] CGLIB 주의사항
> - `final` 클래스나 `final` 메서드는 CGLIB 프록시 적용 불가
> - 기본 생성자(no-arg constructor)가 있어야 CGLIB 프록시 생성 가능 (Objenesis 사용 시 불필요)

---

## Self-Invocation 문제

> [!important] AOP 자기 호출(Self-Invocation) 함정
> Spring AOP는 **프록시 기반**이다. 같은 클래스 내에서 `this.method()`를 호출하면 **프록시를 거치지 않아** AOP가 적용되지 않는다.

```java
@Service
public class OrderService {

    @Transactional
    public void processOrder(Long orderId) {
        // 외부에서 호출 시: 프록시 → @Transactional 적용 O
        validate(orderId);      // ← 같은 클래스 내부 호출!
                                //   this.validate() = 프록시 우회
                                //   @Transactional 적용 X
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void validate(Long orderId) {
        // processOrder() 내부에서 호출 시 별도 TX 생성 안 됨!
    }
}
```

```
외부 호출 (정상):
  Client ──▶ Proxy ──▶ OrderService.processOrder()  ← AOP 적용 O

자기 호출 (문제):
  Client ──▶ Proxy ──▶ OrderService.processOrder()
                              │ (this.validate() 호출)
                              ▼
                        OrderService.validate()  ← Proxy 우회! AOP 적용 X
```

### 해결 방법

```java
// 해결 1: 별도 Bean으로 분리 (권장)
@Service
public class OrderValidationService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void validate(Long orderId) { ... }
}

@Service
public class OrderService {
    private final OrderValidationService validationService;

    @Transactional
    public void processOrder(Long orderId) {
        validationService.validate(orderId);  // 다른 빈 → 프록시 거침
    }
}

// 해결 2: ApplicationContext에서 자기 자신 빈을 가져오기 (비권장)
@Service
public class OrderService implements ApplicationContextAware {
    private OrderService self;

    @Override
    public void setApplicationContext(ApplicationContext ctx) {
        this.self = ctx.getBean(OrderService.class);  // 프록시 인스턴스
    }

    public void processOrder(Long orderId) {
        self.validate(orderId);  // 프록시를 거침
    }
}
```

---

## AOP 실용 예시

### 실행 시간 측정 Aspect

```java
@Aspect
@Component
public class PerformanceAspect {

    @Around("@annotation(com.example.annotation.MeasureTime)")
    public Object measureExecutionTime(ProceedingJoinPoint pjp) throws Throwable {
        StopWatch sw = new StopWatch();
        sw.start();
        Object result = pjp.proceed();
        sw.stop();

        log.info("[성능] {}.{} : {}ms",
            pjp.getSignature().getDeclaringType().getSimpleName(),
            pjp.getSignature().getName(),
            sw.getTotalTimeMillis());
        return result;
    }
}
```

### @Transactional 내부 동작 (AOP)

```
트랜잭션 AOP 처리 흐름:

외부 호출 ──▶ TransactionInterceptor (Proxy)
                   │
                   ▼ (Advice: @Around)
         TransactionManager.begin()     ← 트랜잭션 시작
                   │
                   ▼
         실제 Service 메서드 실행
                   │
           ┌───────┴────────┐
           │                │
        정상 반환         예외 발생
           │                │
    commit()          rollback()
           │                │
           └───────┬────────┘
                   │
           TransactionManager 정리
```

---

## Related Concepts

- [[02-Spring-Data-JPA]] — @Transactional 상세 속성
- [[01-Spring-Web-MVC]] — @ControllerAdvice, 예외 처리
- [[03-Spring-Config-Testing]] — 테스트에서 AOP 동작
