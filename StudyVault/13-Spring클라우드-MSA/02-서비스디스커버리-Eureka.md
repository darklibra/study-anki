---
tags:
  - spring-cloud
  - eureka
  - service-discovery
  - load-balancing
  - msa
chapter: 13-02
source: "스프링으로 하는 마이크로서비스 구축"
created: 2026-03-05
---

# 02. 서비스 디스커버리 & Eureka

## 서비스 디스커버리의 필요성

> [!important] 클라우드 환경의 문제
> 모놀리식 환경에서는 서버 IP가 고정되어 있었습니다.  
> 클라우드/MSA 환경에서는:
> - 서비스 인스턴스가 **동적으로 생성/삭제**됨
> - **IP 주소가 자동 할당**되어 사전에 알 수 없음
> - **수평 확장** 시 동일 서비스가 여러 인스턴스로 실행됨
>
> → 서비스 위치를 동적으로 찾는 **서비스 디스커버리**가 필수

```
전통적 방식:
Client ──하드코딩된 IP:PORT──▶ Server (192.168.1.10:8080)

서비스 디스커버리:
Client ──"product-service 어디있어?"──▶ [Service Registry]
       ◀──"192.168.1.10:8080, 192.168.1.11:8080"──
Client ──로드밸런싱──▶ 선택된 인스턴스
```

---

## Netflix Eureka 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                      Eureka Server                          │
│                   (서비스 레지스트리)                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Service Registry Table                             │   │
│  │  product-service  → [10.0.0.1:8081, 10.0.0.2:8081] │   │
│  │  review-service   → [10.0.0.3:8082]                 │   │
│  │  recommendation   → [10.0.0.4:8083, 10.0.0.5:8083] │   │
│  └─────────────────────────────────────────────────────┘   │
└───────────┬─────────────────┬───────────────────────────────┘
            │ ①등록/갱신       │ ③조회
            ▼                 ▼
┌─────────────────┐    ┌─────────────────────────────────────┐
│  Product Service │    │    Composite Service                │
│  (Eureka Client) │    │    (Eureka Client + LoadBalancer)   │
│                 │    │                                     │
│ Register ──────▶│    │  ┌──────────────────────────────┐  │
│ Renew (30s) ───▶│    │  │  Client-Side Load Balancer   │  │
│ Cancel ────────▶│    │  │  (Spring Cloud LoadBalancer)  │  │
└─────────────────┘    │  └──────────┬───────────────────┘  │
                       └────────────②캐시된 레지스트리 사용────┘
                                     │ ④선택된 인스턴스 호출
                                     ▼
                            ┌─────────────────┐
                            │  Product Service │
                            │  Instance       │
                            └─────────────────┘
```

### Eureka 클라이언트 라이프사이클

| 단계 | 동작 | 설명 |
|------|------|------|
| **Register (등록)** | 시작 시 1회 | 서비스 시작 시 Eureka Server에 자신을 등록 |
| **Renew (갱신)** | 30초마다 | 하트비트를 보내 살아있음을 알림 |
| **Fetch Registry (조회)** | 30초마다 | 서비스 목록을 로컬에 캐시 |
| **Cancel (취소)** | 종료 시 1회 | 정상 종료 시 Eureka Server에 등록 해제 |
| **Eviction (퇴거)** | 90초 후 자동 | 하트비트 미수신 시 Eureka Server가 제거 |

---

## Eureka Server 설정

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
// EurekaServerApplication.java
@SpringBootApplication
@EnableEurekaServer  // Eureka Server 활성화
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
# application.yml (Eureka Server)
server:
  port: 8761

eureka:
  client:
    registerWithEureka: false   # 자기 자신을 등록하지 않음
    fetchRegistry: false        # 자신의 레지스트리를 조회하지 않음
  server:
    waitTimeInMsWhenSyncEmpty: 0  # 시작 대기 시간 (개발용: 0)
```

---

## Eureka Client 설정

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```java
// Spring Boot 3.x: @EnableDiscoveryClient 생략 가능 (자동 감지)
@SpringBootApplication
public class ProductServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductServiceApplication.class, args);
    }
}
```

```yaml
# application.yml (Eureka Client)
spring:
  application:
    name: product-service   # 서비스 식별자 (레지스트리 등록명)

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/  # Eureka Server 주소
  instance:
    preferIpAddress: true                          # IP로 등록 (hostname 대신)
    instanceId: ${spring.application.name}:${server.port}
```

> [!important] spring.application.name
> 이 값이 서비스 디스커버리에서 사용하는 **논리적 서비스명**입니다.  
> 다른 서비스에서 이 이름으로 호출합니다: `http://product-service/product/{id}`

---

## Client-Side vs Server-Side Load Balancing

```
Server-Side Load Balancing:
Client ──▶ [Load Balancer (L4/L7)] ──▶ Server Instance 1
                                   └──▶ Server Instance 2
                                   └──▶ Server Instance 3
(클라이언트는 LB 주소만 알면 됨. LB가 SPOF)

Client-Side Load Balancing (Spring Cloud):
                    ┌──── 레지스트리 캐시 ────┐
                    │  product-service:      │
                    │  [10.0.1:8081,         │
                    │   10.0.2:8081]         │
Client ──LB 로직──▶ └────────────────────────┘
       ──직접 호출──▶ Server Instance (선택됨)
```

| 항목 | Server-Side LB | Client-Side LB |
|------|---------------|----------------|
| **위치** | 별도 인프라 (Nginx, AWS ALB) | 클라이언트 내장 |
| **SPOF** | LB가 단일 장애점 | 없음 |
| **서비스 목록** | LB가 관리 | 클라이언트가 캐시 |
| **복잡도** | 인프라 관리 필요 | 클라이언트 로직 복잡 |
| **적합한 환경** | 전통적 배포 | 클라우드 네이티브, MSA |

---

## Spring Cloud LoadBalancer 사용법

> [!tip] Ribbon → Spring Cloud LoadBalancer
> Spring Cloud 2020 이후 Netflix Ribbon이 Maintenance 상태로 전환되어  
> **Spring Cloud LoadBalancer**가 공식 대체제입니다.

### RestTemplate 방식 (동기)

```java
@Configuration
public class Config {

    @Bean
    @LoadBalanced  // 이 어노테이션으로 서비스명 기반 호출 활성화
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}

@Service
public class ProductCompositeService {

    @Autowired
    private RestTemplate restTemplate;

    public Product getProduct(int productId) {
        // "product-service"가 Eureka에서 실제 IP로 변환됨
        String url = "http://product-service/product/" + productId;
        return restTemplate.getForObject(url, Product.class);
    }
}
```

### WebClient 방식 (비동기/리액티브)

```java
@Configuration
public class Config {

    @Bean
    @LoadBalanced
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}

@Service
public class ProductCompositeService {

    private final WebClient.Builder webClient;

    public Mono<Product> getProduct(int productId) {
        return webClient.build()
            .get()
            .uri("http://product-service/product/" + productId)
            .retrieve()
            .bodyToMono(Product.class);
    }
}
```

---

## 셀프-프리저베이션 (Self-Preservation Mode)

> [!warning] Self-Preservation Mode란?
> Eureka Server가 짧은 시간 내에 많은 하트비트를 잃을 경우,  
> 네트워크 파티션으로 판단하여 서비스 목록을 **지우지 않는** 모드입니다.
>
> - 활성화 조건: 기대 하트비트의 85% 미만 수신 시
> - 목적: 네트워크 문제로 살아있는 서비스가 제거되는 것을 방지
> - 위험: 실제로 죽은 서비스가 레지스트리에 남아있을 수 있음

```yaml
# 개발 환경에서는 비활성화 권장
eureka:
  server:
    enableSelfPreservation: false  # 프로덕션에서는 true (기본값)
    evictionIntervalTimerInMs: 5000
```

---

## Eureka 대안 비교

| 도구 | 특징 | 적합한 환경 |
|------|------|-------------|
| **Netflix Eureka** | AP 시스템, 최종 일관성, Java 생태계 친화 | Spring Cloud MSA |
| **Consul** | CP 시스템, 헬스 체크 내장, KV 저장소 | 다중 데이터센터 |
| **Zookeeper** | CP 시스템, 강한 일관성, 복잡한 설정 | Kafka, 레거시 시스템 |
| **K8s Service** | K8s 네이티브, DNS 기반, 클러스터 내부 | Kubernetes 환경 |
| **Istio Service Mesh** | Envoy 사이드카, 투명한 로드밸런싱 | 서비스 메시 환경 |

> [!tip] CAP 이론 관점
> - **Eureka (AP)**: 네트워크 분리 시에도 서비스 계속 응답 (가용성 우선)
> - **Consul/Zookeeper (CP)**: 일관성 보장, 분리 시 일부 노드 응답 거부

---

## 전체 흐름 요약

```
① 서비스 시작
   product-service 인스턴스 A ──Register──▶ Eureka Server
   product-service 인스턴스 B ──Register──▶ Eureka Server

② 주기적 갱신 (30초마다)
   인스턴스 A ──Heartbeat──▶ Eureka Server
   인스턴스 B ──Heartbeat──▶ Eureka Server

③ 클라이언트가 레지스트리 조회 (30초마다 캐시 갱신)
   composite-service ◀──ServiceList──── Eureka Server

④ 실제 요청 (클라이언트 사이드 LB)
   composite-service ──라운드 로빈──▶ 인스턴스 A 또는 B

⑤ 서비스 종료 시
   인스턴스 A ──Cancel──▶ Eureka Server (레지스트리 제거)
```

---

## 관련 개념

- [[01-MSA-기초-SpringBoot|MSA 기초 & Spring Boot]]
- [[03-게이트웨이-구성관리|API 게이트웨이 & 구성 관리]]
- [[04-탄력성-Resilience4j|탄력성 패턴 - Resilience4j]]
- [[10-카프카/01-카프카-기초|카프카 기초 (비동기 통신)]]
