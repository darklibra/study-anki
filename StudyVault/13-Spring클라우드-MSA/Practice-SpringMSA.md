---
tags:
  - spring-cloud
  - msa
  - practice
  - quiz
chapter: 13-practice
source: "스프링으로 하는 마이크로서비스 구축"
created: 2026-03-05
---

# Practice: Spring Cloud MSA 연습 문제

## 학습 목표

이 연습 문제들을 통해 다음을 확인합니다:
- 서비스 디스커버리와 로드밸런싱의 차이를 설명할 수 있다
- Resilience4j 패턴의 동작 원리와 설정을 이해한다
- Spring Cloud Config의 동적 갱신 메커니즘을 설명할 수 있다
- 분산 추적, Docker, K8s의 핵심 개념을 이해한다

---

## 문제 1

> [!question] 서비스 디스커버리에서 클라이언트 사이드 로드밸런싱이 서버 사이드 로드밸런싱보다 유리한 점은 무엇인가?

> [!answer]- 정답 보기
> **클라이언트 사이드 로드밸런싱의 장점:**
>
> 1. **단일 장애점 (SPOF) 제거**
>    - 서버 사이드 LB는 LB 자체가 SPOF입니다
>    - 클라이언트 사이드는 각 클라이언트가 독립적으로 동작하므로 SPOF 없음
>
> 2. **네트워크 홉 감소**
>    - 서버 사이드: Client → LB → Service (2홉)
>    - 클라이언트 사이드: Client → Service (1홉)
>    - 지연 시간 단축
>
> 3. **컨텍스트 기반 라우팅**
>    - 클라이언트가 요청 컨텍스트(지역, 사용자 유형 등)를 알고 있으므로 더 지능적인 라우팅 가능
>
> 4. **레지스트리 캐싱**
>    - 클라이언트가 서비스 목록을 로컬 캐시로 보유
>    - Eureka Server 일시 장애에도 캐시로 계속 동작 가능
>
> **단점:**
> - 클라이언트에 로드밸런싱 로직이 포함되어야 함 (복잡도 증가)
> - 레지스트리 캐시로 인한 약간의 정보 지연 (30초)
> - 다양한 언어/프레임워크 환경에서는 각각 구현 필요
>
> **Spring 구현:**
> ```java
> @Bean
> @LoadBalanced  // 이 어노테이션 하나로 클라이언트 사이드 LB 활성화
> public RestTemplate restTemplate() { return new RestTemplate(); }
> ```

---

## 문제 2

> [!question] Resilience4j Circuit Breaker의 HALF-OPEN 상태에서 어떤 일이 발생하는가? 이 상태가 필요한 이유는?

> [!answer]- 정답 보기
> **HALF-OPEN 상태 동작:**
>
> 1. **진입 조건**: OPEN 상태에서 `waitDurationInOpenState` (예: 10초) 경과 후
>
> 2. **동작**: `permittedNumberOfCallsInHalfOpenState` (예: 3개) 만큼의 **제한된 요청만 허용**
>    - 나머지 요청은 여전히 즉시 실패 (CallNotPermittedException)
>    - 3개 요청의 성공/실패 결과를 수집
>
> 3. **상태 전이**:
>    - 허용된 요청이 **모두 성공** → **CLOSED** (정상 복구)
>    - 허용된 요청 중 **하나라도 실패** → 다시 **OPEN** (복구 안 됨)
>
> **HALF-OPEN이 필요한 이유:**
>
> OPEN에서 바로 CLOSED로 전환하면:
> - 여전히 불안정한 서비스에 갑자기 대량 트래픽이 쏟아질 수 있음 (Thunder Herd Problem)
> - 서비스가 다시 죽을 수 있음
>
> HALF-OPEN은 **소량의 탐색 요청**으로 서비스 복구 여부를 안전하게 확인합니다.
>
> ```
> CLOSED ──[실패율 >= 50%]──▶ OPEN
>                               │
>                        [10초 경과]
>                               │
>                               ▼
>                           HALF-OPEN ──[3개 요청 모두 성공]──▶ CLOSED
>                               └──────[하나라도 실패]──────▶ OPEN
> ```

---

## 문제 3

> [!question] Spring Cloud Config Server에서 `@RefreshScope`가 필요한 이유는? 이것이 없으면 어떻게 되는가?

> [!answer]- 정답 보기
> **@RefreshScope가 필요한 이유:**
>
> Spring Boot 빈은 **애플리케이션 시작 시 딱 한 번** 생성됩니다.
> Config Server의 설정이 변경되어도, 이미 생성된 빈은 **구 설정값을 계속 사용**합니다.
>
> `/actuator/refresh` 엔드포인트를 호출하면:
> - `@RefreshScope`가 붙은 빈 → **파괴되고 재생성** (새 설정 반영)
> - `@RefreshScope`가 없는 빈 → **아무 변화 없음** (구 설정 유지)
>
> **@RefreshScope 없으면:**
> ```java
> // 이 빈은 시작 시 featureFlag = false로 고정됨
> @RestController
> // @RefreshScope 없음!
> public class MyController {
>     @Value("${feature.flag:false}")
>     private boolean featureFlag;   // Config 변경해도 false 유지
> }
> ```
>
> **@RefreshScope 있으면:**
> ```java
> @RestController
> @RefreshScope  // 이 빈은 /actuator/refresh 호출 시 재생성됨
> public class MyController {
>     @Value("${feature.flag:false}")
>     private boolean featureFlag;   // 새 값 반영됨
> }
> ```
>
> **주의**: `@RefreshScope`는 프록시를 사용하므로 final 클래스나 메서드에는 적용 불가.  
> `@ConfigurationProperties`와 함께 사용하는 것이 더 안전하고 타입 안전합니다.

---

## 문제 4

> [!question] Spring Cloud Gateway의 CircuitBreaker Filter와 Resilience4j `@CircuitBreaker` 어노테이션의 차이점은?

> [!answer]- 정답 보기
> **적용 위치 차이:**
>
> | 항목 | Gateway CircuitBreaker Filter | @CircuitBreaker 어노테이션 |
> |------|------------------------------|--------------------------|
> | **위치** | Gateway 서버 (진입 지점) | 개별 마이크로서비스 내부 |
> | **기술** | Spring Cloud Gateway + Resilience4j | Resilience4j AOP |
> | **보호 대상** | 하위 서비스 전체 | 특정 메서드 |
> | **Fallback** | forward:/fallback URI로 리다이렉트 | fallbackMethod 메서드 호출 |
> | **가시성** | 서비스 무관하게 중앙에서 관리 | 서비스별 코드에 분산 |
>
> **Gateway Filter 예시:**
> ```yaml
> filters:
>   - name: CircuitBreaker
>     args:
>       name: productCB
>       fallbackUri: forward:/fallback/product
> # → Gateway가 product-service 전체를 보호
> ```
>
> **@CircuitBreaker 예시:**
> ```java
> @CircuitBreaker(name = "product", fallbackMethod = "fallback")
> public Product getProduct(int id) { ... }
> // → 이 메서드 호출만 보호
> ```
>
> **권장 패턴:**
> - Gateway Filter: 외부 클라이언트로부터 MSA 전체를 보호 (1차 방어선)
> - @CircuitBreaker: 서비스 내부 서비스 간 호출 보호 (2차 방어선)
> - 두 가지를 **중복 적용**하여 심층 방어(Defense in Depth) 구현

---

## 문제 5

> [!question] Zipkin에서 TraceId와 SpanId의 역할 차이를 설명하고, 어떻게 서비스 병목을 찾는 데 활용하는가?

> [!answer]- 정답 보기
> **TraceId vs SpanId:**
>
> | 개념 | 설명 | 범위 |
> |------|------|------|
> | **TraceId** | 하나의 사용자 요청 전체를 식별하는 ID | 모든 서비스에 동일하게 전파 |
> | **SpanId** | 개별 작업(서비스 호출, DB 쿼리 등) 단위 ID | 작업마다 새로 생성 |
> | **Parent SpanId** | 부모 Span의 ID | 호출 트리 구성에 사용 |
>
> **병목 찾기 과정:**
>
> ```
> TraceId: abc123 로 Zipkin 검색
>
> Gateway (SpanId: s1)        ████████████████████ 450ms
>   Composite (SpanId: s2)      ████████████████ 420ms
>     Product (SpanId: s3)        ███ 80ms
>     Review (SpanId: s4)             ████████████ 300ms  ← 병목!
>     Recommendation (SpanId: s5)   ███ 50ms
> ```
>
> 1. Zipkin UI에서 TraceId로 검색
> 2. 타임라인 뷰에서 각 Span의 시작/종료 시간 확인
> 3. 가장 긴 Span = 병목 지점
> 4. 해당 서비스의 SpanId로 상세 태그/로그 확인
>
> **로그 연계:**
> ```
> # 모든 서비스 로그에 TraceId 포함
> [TraceId: abc123] review-service: DB 쿼리 시작
> [TraceId: abc123] review-service: DB 쿼리 완료 (290ms)  ← DB가 원인!
> ```

---

## 문제 6

> [!question] Docker Compose와 Kubernetes를 선택하는 기준은 무엇인가?

> [!answer]- 정답 보기
> **Docker Compose 선택 기준:**
> - 로컬 개발 환경 구축
> - CI/CD 파이프라인의 통합 테스트
> - 소규모 서비스 (< 5개 서비스)
> - 단일 머신에서 실행 가능한 경우
> - 팀이 K8s를 도입하기 전 단계
>
> **Kubernetes 선택 기준:**
> - 프로덕션 환경 배포
> - 자동 스케일링 필요 (HPA)
> - 자가 치유 (Self-Healing) 필요: Pod 재시작, 헬스 체크
> - 롤링 업데이트 / 블루-그린 / 카나리 배포 필요
> - 멀티 노드 클러스터 운영
> - 서비스 수가 많고 복잡한 의존성
> - 팀에 DevOps/인프라 전문가 있는 경우
>
> **일반적인 발전 경로:**
> ```
> 로컬 개발      CI 테스트        스테이징/프로덕션
> docker-compose → docker-compose → Kubernetes + Helm
> ```
>
> **핵심 차이:**
>
> | 항목 | Docker Compose | Kubernetes |
> |------|---------------|------------|
> | 자동 확장 | 없음 | HPA 지원 |
> | 자가 치유 | 제한적 | 완전 지원 |
> | 멀티 호스트 | 불가 (단일 머신) | 기본 지원 |
> | 롤링 업데이트 | 복잡 | 기본 지원 |
> | 운영 복잡도 | 낮음 | 높음 |

---

## 문제 7

> [!question] Kubernetes ConfigMap과 Secret의 차이는 무엇이며, Secret은 실제로 어떻게 저장되는가? 보안상 주의점은?

> [!answer]- 정답 보기
> **ConfigMap vs Secret:**
>
> | 항목 | ConfigMap | Secret |
> |------|-----------|--------|
> | **용도** | 일반 설정 (환경변수, 파일) | 민감 데이터 (비밀번호, 토큰, 인증서) |
> | **인코딩** | 평문 | Base64 인코딩 (암호화 X) |
> | **etcd 저장** | 평문 | Base64 (기본), 암호화 옵션 |
> | **메모리 마운트** | 디스크 | tmpfs (메모리, 디스크 미기록 가능) |
> | **접근 제어** | RBAC | RBAC (더 엄격하게 제한 권장) |
>
> **Secret 저장 방식:**
> ```yaml
> # Secret 생성 - base64 인코딩 (암호화가 아님!)
> data:
>   password: bXlwYXNzd29yZA==  # echo -n 'mypassword' | base64
>
> # 복호화 가능:
> echo bXlwYXNzd29yZA== | base64 -d  # → mypassword
> ```
>
> **보안 주의점:**
> 1. **Base64는 암호화가 아님** - 누구나 디코딩 가능
> 2. **etcd 암호화** - K8s 클러스터의 etcd를 암호화 설정 필요
> 3. **RBAC 제한** - Secret 조회 권한을 최소화
> 4. **소스코드에 Secret YAML 커밋 금지**
>
> **권장 보안 솔루션:**
> - **HashiCorp Vault** + Vault Agent Injector
> - **AWS Secrets Manager** / **GCP Secret Manager**
> - **Sealed Secrets** (Bitnami) - 공개키로 암호화하여 Git에 저장 가능
> - **External Secrets Operator** - 외부 시크릿 저장소 연동

---

## 문제 8

> [!question] MSA에서 동기 통신(REST)과 비동기 통신(메시지)의 선택 기준은 무엇인가? 각각 적합한 시나리오를 예시와 함께 설명하라.

> [!answer]- 정답 보기
> **동기 통신 (REST/gRPC) 선택 기준:**
>
> - **즉각적인 응답이 필요한 경우**
> - 요청-응답 패턴이 자연스러운 경우
> - 트랜잭션 결과를 즉시 알아야 하는 경우
>
> **동기 통신 적합한 시나리오:**
> ```
> 1. 상품 정보 조회 API
>    Client → GET /product/123 → Product Service → 즉시 응답 필요
>
> 2. 결제 처리 (즉시 성공/실패 확인 필요)
>    Client → POST /payment → Payment Service → 성공/실패 즉시 반환
>
> 3. 로그인 인증
>    Client → POST /auth/login → Auth Service → JWT 토큰 즉시 반환
> ```
>
> **비동기 통신 (Kafka/RabbitMQ) 선택 기준:**
>
> - **느슨한 결합**이 중요한 경우
> - 처리 시간이 길어도 되는 경우
> - **이벤트 기반** 아키텍처
> - 서비스 간 **독립성** 보장 필요
> - 높은 처리량, 버퍼링 필요
>
> **비동기 통신 적합한 시나리오:**
> ```
> 1. 주문 완료 후 이메일 발송
>    Order Service → [주문완료 이벤트] → Notification Service
>    (사용자는 이메일 발송 완료를 기다릴 필요 없음)
>
> 2. 재고 업데이트 (eventual consistency 허용)
>    Order Service → [재고감소 이벤트] → Inventory Service
>
> 3. 로그 수집 / 감사 (Audit) 이벤트
>    각 서비스 → [이벤트] → Audit Service
>    (고가용성, 순서 보장 불필요)
>
> 4. 데이터 동기화 (CQRS)
>    Command Service → [변경 이벤트] → Read Model Service
> ```
>
> **판단 기준 요약:**
>
> | 질문 | YES → | NO → |
> |------|-------|------|
> | 즉각적인 응답이 필요한가? | 동기 (REST) | 비동기 |
> | 서비스 간 독립성이 중요한가? | 비동기 | 동기 |
> | 처리 실패 시 재시도가 중요한가? | 비동기 (메시지 큐) | 동기 |
> | 응답을 기다릴 수 없는가? | 비동기 | 동기 |
> | 트랜잭션 원자성이 필요한가? | 동기 (Saga 패턴 고려) | 비동기 |

---

## 추가 퀴즈: 빠른 확인

> [!question] Q: Spring Cloud Config에서 `optional:configserver:` 접두사의 의미는?

> [!answer]- 정답 보기
> Config Server에 연결 실패해도 애플리케이션이 **정상 시작**됩니다.  
> `optional:` 없으면 → Config Server 연결 실패 시 애플리케이션 시작 실패.  
> 개발 환경에서 Config Server 없이 로컬 실행할 때 유용합니다.

---

> [!question] Q: Eureka Self-Preservation Mode를 개발 환경에서 비활성화하는 이유는?

> [!answer]- 정답 보기
> 개발 환경에서는 서비스를 자주 시작/중지합니다.  
> Self-Preservation Mode가 활성화되면 죽은 서비스가 레지스트리에 남아있어  
> 존재하지 않는 서비스로 요청이 라우팅되는 문제가 발생합니다.  
> 프로덕션에서는 네트워크 파티션 보호를 위해 **활성화 권장**합니다.

---

> [!question] Q: Resilience4j에서 `slidingWindowType: COUNT_BASED` vs `TIME_BASED`의 차이는?

> [!answer]- 정답 보기
> - **COUNT_BASED**: 최근 N번의 호출 기준으로 실패율 계산 (예: slidingWindowSize=5 → 최근 5번)
> - **TIME_BASED**: 최근 N초 동안의 호출 기준으로 실패율 계산 (예: slidingWindowSize=10 → 최근 10초)
>
> 트래픽이 일정하면 COUNT_BASED, 트래픽 변동이 크면 TIME_BASED가 더 정확합니다.

---

## Related Concepts

- [[01-MSA-기초-SpringBoot|MSA 기초 & Spring Boot]]
- [[02-서비스디스커버리-Eureka|서비스 디스커버리 - Eureka]]
- [[03-게이트웨이-구성관리|API 게이트웨이 & 구성 관리]]
- [[04-탄력성-Resilience4j|탄력성 패턴 - Resilience4j]]
- [[05-분산추적-Docker-K8s|분산 추적 & Docker & Kubernetes]]
- [[06-시스템설계/01-시스템설계-기초|시스템 설계 기초]]
- [[08-소프트웨어아키텍처/02-분산시스템-패턴|분산 시스템 패턴]]
- [[10-카프카/01-카프카-기초|카프카 기초]]
- [[12-Spring기초/01-Spring-핵심원리|Spring 핵심 원리]]
