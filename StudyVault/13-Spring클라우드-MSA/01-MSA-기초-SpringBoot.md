---
tags:
  - spring-cloud
  - msa
  - spring-boot
  - microservices
  - restful
chapter: 13-01
source: "스프링으로 하는 마이크로서비스 구축"
created: 2026-03-05
---

# 01. MSA 기초 & Spring Boot

## 마이크로서비스란?

> [!important] 마이크로서비스 3대 원칙
> 1. **독립적 배포** - 다른 서비스에 영향 없이 단독 배포 가능
> 2. **느슨한 결합 (Loose Coupling)** - 서비스 간 의존성 최소화
> 3. **단일 책임 (Single Responsibility)** - 하나의 비즈니스 도메인에 집중

마이크로서비스는 작고 독립적으로 배포 가능한 서비스들의 집합으로, 각 서비스는 명확한 경계와 인터페이스를 가집니다.

---

## 모놀리식 vs 마이크로서비스 비교

| 항목 | 모놀리식 (Monolithic) | 마이크로서비스 (MSA) |
|------|----------------------|---------------------|
| **배포 단위** | 전체 애플리케이션 | 개별 서비스 |
| **개발 속도** | 초기 빠름, 규모 커질수록 느림 | 초기 느림, 장기적으로 빠름 |
| **확장성** | 수직 확장 (Scale-Up) | 수평 확장 (Scale-Out), 서비스별 독립 |
| **기술 스택** | 단일 기술 스택 | 서비스별 최적 기술 선택 가능 |
| **장애 격리** | 단일 장애점 (SPOF) | 부분 장애, 나머지 정상 운영 |
| **운영 복잡도** | 낮음 | 높음 (분산 시스템) |
| **데이터 관리** | 공유 DB | 서비스별 독립 DB |
| **테스트** | 단순 (End-to-End) | 복잡 (계약 테스트, 통합 테스트) |
| **팀 구조** | 기능별 팀 | 서비스별 자율 팀 (Conway's Law) |

> [!tip] 언제 MSA를 선택할까?
> - 팀 규모가 크고 독립적 배포가 중요한 경우
> - 서비스별 트래픽 차이가 큰 경우 (부분 확장 필요)
> - 장애 격리가 비즈니스 핵심 요구사항인 경우
> - 기술 다양성이 필요한 경우

---

## Spring Boot MSA 핵심 구성 요소

책에서 다루는 예제 시스템 구조:

```
┌─────────────────────────────────────────────────────┐
│              Product Composite Service               │
│         (클라이언트 요청을 집계하는 API 게이트웨이)          │
└──────────────┬──────────────┬───────────────────────┘
               │              │              │
    ┌──────────▼──────┐ ┌─────▼──────┐ ┌───▼──────────────┐
    │ Product Service │ │   Review   │ │  Recommendation  │
    │  (상품 정보 관리) │ │  Service  │ │     Service      │
    │                 │ │ (리뷰 관리) │ │  (추천 정보 관리)  │
    └─────────────────┘ └────────────┘ └──────────────────┘
```

### 프로젝트 구조

| 모듈 | 역할 | 설명 |
|------|------|------|
| `api` | 인터페이스 프로젝트 | 서비스 간 공유 API 정의 (DTO, Interface) |
| `util` | 공통 유틸리티 | 공통 예외 처리, HTTP 유틸리티 등 |
| `product-service` | 핵심 서비스 | 상품 CRUD 비즈니스 로직 |
| `review-service` | 핵심 서비스 | 리뷰 관련 비즈니스 로직 |
| `recommendation-service` | 핵심 서비스 | 추천 관련 비즈니스 로직 |
| `product-composite-service` | 집계 서비스 | 여러 서비스 결과를 조합 |

```
project-root/
├── api/                          # 공유 API 인터페이스
│   └── src/main/java/.../api/
│       ├── core/product/
│       │   ├── Product.java      # DTO
│       │   └── ProductService.java  # 인터페이스
│       └── composite/
├── util/                         # 공통 유틸리티
│   └── src/main/java/.../util/
│       ├── GlobalControllerExceptionHandler.java
│       └── HttpErrorInfo.java
├── product-service/
├── review-service/
├── recommendation-service/
└── product-composite-service/
```

---

## RESTful API 설계

### 핵심 어노테이션

```java
@RestController
@RequestMapping("/product")
public class ProductController implements ProductService {

    @GetMapping("/{productId}")
    public ResponseEntity<Product> getProduct(
            @PathVariable int productId) {
        // 비즈니스 로직
        Product product = productService.getProduct(productId);
        return ResponseEntity.ok(product);
    }

    @PostMapping
    public ResponseEntity<Product> createProduct(
            @RequestBody Product body) {
        Product created = productService.createProduct(body);
        return ResponseEntity.created(URI.create("/product/" + created.getProductId()))
                             .body(created);
    }

    @DeleteMapping("/{productId}")
    public ResponseEntity<Void> deleteProduct(
            @PathVariable int productId) {
        productService.deleteProduct(productId);
        return ResponseEntity.noContent().build();
    }
}
```

### HTTP 상태 코드 규약

| 코드 | 상황 |
|------|------|
| 200 OK | GET 성공, PUT/PATCH 성공 |
| 201 Created | POST로 자원 생성 성공 |
| 204 No Content | DELETE 성공 |
| 400 Bad Request | 잘못된 요청 (유효성 실패) |
| 404 Not Found | 자원 없음 |
| 422 Unprocessable Entity | 비즈니스 로직 오류 |
| 500 Internal Server Error | 서버 내부 오류 |

---

## 헬스 체크: Spring Boot Actuator

> [!tip] Actuator 의존성 추가
> ```xml
> <dependency>
>     <groupId>org.springframework.boot</groupId>
>     <artifactId>spring-boot-starter-actuator</artifactId>
> </dependency>
> ```

```yaml
# application.yml
management:
  endpoint:
    health:
      show-details: always   # 상세 헬스 정보 노출
  endpoints:
    web:
      exposure:
        include: health,info,metrics,circuitbreakers
```

| 엔드포인트 | 설명 |
|-----------|------|
| `/actuator/health` | 서비스 상태 확인 (UP/DOWN) |
| `/actuator/info` | 서비스 메타정보 |
| `/actuator/metrics` | 메트릭 데이터 |
| `/actuator/circuitbreakers` | Resilience4j 서킷 브레이커 상태 |
| `/actuator/refresh` | 설정 새로고침 (Config Server 연동) |

---

## C4 모델: 아키텍처 문서화

```
Level 1: System Context (시스템 전체 맥락)
    └── Level 2: Container (실행 단위: 서비스, DB)
            └── Level 3: Component (모듈/클래스 단위)
                    └── Level 4: Code (구현 코드)
```

> [!tip] C4 모델 활용
> - **System Context**: 사용자, 외부 시스템과의 관계
> - **Container**: 각 마이크로서비스, 데이터베이스, 메시지 브로커
> - **Component**: 컨트롤러, 서비스, 리포지토리 레이어
> - **Code**: 실제 클래스 다이어그램

---

## MSA 통신 패턴

### 동기 통신 vs 비동기 통신

```
동기 통신 (Synchronous):
Client ──요청──▶ Service A ──요청──▶ Service B
                             ◀──응답──
        ◀──응답──

비동기 통신 (Asynchronous):
Client ──요청──▶ Service A ──이벤트 발행──▶ [Message Queue]
        ◀──즉시 응답                               │
                                    Service B ◀──이벤트 구독──┘
```

| 항목 | 동기 (REST/gRPC) | 비동기 (메시지 큐) |
|------|-----------------|------------------|
| **프로토콜** | HTTP/HTTPS, gRPC | Kafka, RabbitMQ |
| **결합도** | 상대적으로 높음 | 느슨한 결합 |
| **응답 시간** | 즉시 응답 필요 | 나중에 처리 가능 |
| **장애 전파** | 연쇄 장애 위험 | 격리 용이 |
| **복잡도** | 낮음 | 높음 (메시지 브로커 관리) |
| **적합한 경우** | 즉각적 결과 필요 | 이벤트 기반, 배치 처리 |

> [!warning] 동기 통신의 위험
> Service A → Service B → Service C 체인에서 Service C가 느려지면 전체 체인이 지연됩니다. [[04-탄력성-Resilience4j|Circuit Breaker]]로 이를 방어해야 합니다.

---

## 관련 개념

- [[02-서비스디스커버리-Eureka|서비스 디스커버리 - Eureka]]
- [[03-게이트웨이-구성관리|API 게이트웨이 & 구성 관리]]
- [[04-탄력성-Resilience4j|탄력성 패턴 - Resilience4j]]
- [[05-분산추적-Docker-K8s|분산 추적 & 컨테이너]]
- [[12-Spring기초/01-Spring-핵심원리|Spring 핵심 원리]]
