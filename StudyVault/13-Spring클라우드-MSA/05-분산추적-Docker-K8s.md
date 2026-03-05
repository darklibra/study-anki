---
tags:
  - spring-cloud
  - distributed-tracing
  - zipkin
  - docker
  - kubernetes
  - observability
chapter: 13-05
source: "스프링으로 하는 마이크로서비스 구축"
created: 2026-03-05
---

# 05. 분산 추적 & Docker & Kubernetes

## Part 1: 분산 추적 (Distributed Tracing)

### 분산 추적의 필요성

> [!important] MSA 환경의 디버깅 어려움
> 하나의 요청이 여러 서비스를 거칠 때, 어느 서비스에서 지연이 발생했는지 알기 어렵습니다.
> ```
> Client → Gateway → Composite → Product → Review → Recommendation
>                                              ↑
>                                     여기서 500ms 지연 발생!
>                                     (어떻게 찾을까?)
> ```

**분산 추적**은 요청에 고유 식별자를 부여하고, 각 서비스에서의 처리 정보를 수집/시각화합니다.

---

### 핵심 개념: TraceId & SpanId

```
한 번의 사용자 요청:
TraceId: abc123 (전체 요청 추적)

┌──────────────────────────────────────────────────────────┐
│ Gateway        SpanId: span-1   (0ms ~ 450ms)           │
│  └── Composite SpanId: span-2   (10ms ~ 440ms)          │
│       ├── Product Service SpanId: span-3  (20ms ~ 100ms) │
│       ├── Review Service  SpanId: span-4  (120ms ~ 420ms)│  ← 지연!
│       └── Recommendation  SpanId: span-5  (130ms ~ 180ms)│
└──────────────────────────────────────────────────────────┘

각 서비스 로그:
[TraceId: abc123] [SpanId: span-3] product-service: 처리 완료 (80ms)
[TraceId: abc123] [SpanId: span-4] review-service: 처리 완료 (300ms) ← 병목
```

| 개념 | 설명 | 범위 |
|------|------|------|
| **TraceId** | 하나의 요청 전체를 추적하는 ID | 모든 서비스에 동일 |
| **SpanId** | 개별 작업(서비스 호출) 단위 ID | 서비스마다 고유 |
| **Parent SpanId** | 부모 Span의 ID | 호출 트리 구성 |
| **Baggage** | 서비스 간 전파되는 키-값 데이터 | TraceId와 함께 전파 |

---

### Spring Cloud Sleuth / Micrometer Tracing

> [!tip] Spring Boot 3.x 변경사항
> Spring Boot 3.x부터 **Spring Cloud Sleuth**가 **Micrometer Tracing**으로 대체되었습니다.
> - Spring Boot 2.x: `spring-cloud-starter-sleuth` + `spring-cloud-sleuth-zipkin`
> - Spring Boot 3.x: `micrometer-tracing-bridge-brave` + `zipkin-reporter-brave`

```xml
<!-- Spring Boot 3.x pom.xml -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 1.0    # 1.0 = 100% 샘플링 (프로덕션에서는 0.1~0.5 권장)

spring:
  zipkin:
    base-url: http://zipkin:9411   # Zipkin 서버 주소
```

```java
// TraceId/SpanId는 자동으로 로그에 포함됨
// logback-spring.xml 패턴:
// %d{HH:mm:ss.SSS} [%thread] [%X{traceId},%X{spanId}] %-5level %logger - %msg%n

@Service
@Slf4j
public class ProductService {

    public Product getProduct(int productId) {
        // 로그 자동으로 TraceId, SpanId 포함
        log.info("Fetching product: {}", productId);
        return repository.findById(productId).orElseThrow();
    }
}
```

---

### Zipkin: 추적 정보 수집/시각화

```
┌─────────────────────────────────────────────────────────┐
│                    Zipkin Server                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Zipkin UI (localhost:9411)           │  │
│  │  - 서비스 의존성 그래프                            │  │
│  │  - Trace 타임라인 (각 Span 시간 시각화)            │  │
│  │  - 서비스별 지연 통계                              │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │  저장소: 메모리(개발), Elasticsearch(프로덕션)      │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
         ▲              ▲               ▲
  HTTP/Kafka 리포팅
         │              │               │
  Gateway       Composite       Product/Review/...
  서비스         서비스           서비스들
```

```yaml
# docker-compose.yml - Zipkin 실행
services:
  zipkin:
    image: openzipkin/zipkin:latest
    ports:
      - "9411:9411"
    environment:
      STORAGE_TYPE: mem    # 프로덕션: elasticsearch
```

---

### EFK 스택: 로그 중앙화

> [!tip] EFK = Elasticsearch + Fluentd + Kibana
> 분산된 마이크로서비스의 로그를 중앙에서 수집하고 검색/시각화합니다.

```
┌──────────────────────────────────────────────────────────┐
│                    EFK 스택                              │
│                                                          │
│  각 서비스 로그 → [Fluentd] → [Elasticsearch] → [Kibana] │
│                  (수집/변환)    (저장/인덱싱)   (시각화)   │
│                                                          │
│  Kibana에서 TraceId로 모든 서비스 로그 검색 가능           │
└──────────────────────────────────────────────────────────┘
```

| 구성요소 | 역할 | 대안 |
|---------|------|------|
| **Elasticsearch** | 로그 저장, 전문 검색 | OpenSearch |
| **Fluentd** | 로그 수집/파싱/라우팅 | Logstash, Filebeat |
| **Kibana** | 로그 검색 UI, 대시보드 | Grafana |

---

### Istio: 서비스 메시 개요

> [!tip] 서비스 메시 (Service Mesh)
> Resilience4j, Zipkin, 로드밸런싱 등을 **애플리케이션 코드 없이** 인프라 레벨에서 처리합니다.

```
기존 MSA:
서비스 A ──코드 내 Circuit Breaker, 추적 로직──▶ 서비스 B

Istio (Service Mesh):
서비스 A ──▶ [Envoy Sidecar] ──▶ [Envoy Sidecar] ──▶ 서비스 B
              (자동 Circuit Breaker, mTLS, 추적)
```

| Istio 기능 | 설명 |
|-----------|------|
| **Traffic Management** | 로드밸런싱, 카나리 배포, A/B 테스트 |
| **Security (mTLS)** | 서비스 간 자동 암호화, 인증 |
| **Observability** | 자동 분산 추적, 메트릭, 로그 |
| **Circuit Breaking** | Envoy 레벨에서 처리 |
| **Envoy Sidecar** | 각 Pod에 자동 주입, 모든 트래픽 처리 |

---

## Part 2: Docker

### Spring Boot 앱 도커화

```dockerfile
# Dockerfile - 멀티 스테이지 빌드
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace/app

COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .
COPY src src

RUN ./mvnw install -DskipTests
RUN mkdir -p target/dependency && \
    (cd target/dependency; jar -xf ../*.jar)

# 실행 스테이지 (JRE만 포함, 이미지 경량화)
FROM eclipse-temurin:21-jre-jammy
VOLUME /tmp

ARG DEPENDENCY=/workspace/app/target/dependency
COPY --from=builder ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY --from=builder ${DEPENDENCY}/META-INF /app/META-INF
COPY --from=builder ${DEPENDENCY}/BOOT-INF/classes /app

ENTRYPOINT ["java", "-cp", "app:app/lib/*", \
            "com.example.ProductServiceApplication"]
```

```bash
# Spring Boot Maven 플러그인으로 이미지 빌드 (권장)
./mvnw spring-boot:build-image \
    -Dspring-boot.build-image.imageName=myorg/product-service:latest

# 이미지 실행
docker run -p 8080:8080 \
    -e SPRING_PROFILES_ACTIVE=docker \
    myorg/product-service:latest
```

---

### docker-compose.yml 예시

```yaml
# docker-compose.yml
version: '3.8'

services:
  # 인프라 서비스
  eureka:
    image: myorg/eureka-server:latest
    ports:
      - "8761:8761"
    environment:
      - SPRING_PROFILES_ACTIVE=docker

  config-server:
    image: myorg/config-server:latest
    ports:
      - "8888:8888"
    environment:
      - SPRING_PROFILES_ACTIVE=docker,native
    volumes:
      - ./config-repo:/config-repo

  gateway:
    image: myorg/gateway:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=docker
    depends_on:
      - eureka
      - config-server

  # 비즈니스 서비스
  product-service:
    image: myorg/product-service:latest
    environment:
      - SPRING_PROFILES_ACTIVE=docker
    depends_on:
      - eureka
      - config-server
      - mongodb

  mongodb:
    image: mongo:7
    volumes:
      - mongo-data:/data/db

  zipkin:
    image: openzipkin/zipkin:latest
    ports:
      - "9411:9411"

volumes:
  mongo-data:
```

```yaml
# application-docker.yml (도커 환경 설정)
spring:
  config:
    import: "optional:configserver:http://config-server:8888"

eureka:
  client:
    serviceUrl:
      defaultZone: http://eureka:8761/eureka/

spring:
  zipkin:
    base-url: http://zipkin:9411
```

---

## Part 3: Kubernetes (K8s)

### K8s 핵심 개념

```
┌─────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                   │
│  ┌─────────────────────────────────────────────────┐   │
│  │                    Node                         │   │
│  │  ┌──────────────────────────────────────────┐  │   │
│  │  │             Pod                          │  │   │
│  │  │  ┌──────────────┐  ┌──────────────────┐  │  │   │
│  │  │  │  Container   │  │ Sidecar (Istio)  │  │  │   │
│  │  │  │ (Spring Boot)│  │ (Envoy Proxy)    │  │  │   │
│  │  │  └──────────────┘  └──────────────────┘  │  │   │
│  │  └──────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

| 리소스 | 설명 | 역할 |
|--------|------|------|
| **Pod** | 컨테이너의 최소 배포 단위 | 1개 이상의 컨테이너 포함 |
| **Deployment** | Pod 복제본 관리, 롤링 업데이트 | 원하는 상태 선언 |
| **Service** | Pod에 대한 안정적인 네트워크 엔드포인트 | 로드밸런싱, DNS |
| **ConfigMap** | 일반 설정 데이터 저장 | 환경변수, 파일 마운트 |
| **Secret** | 민감 데이터 저장 (base64) | 비밀번호, 토큰 |
| **Ingress** | 외부 트래픽을 Service로 라우팅 | HTTP/HTTPS 라우팅 |
| **HPA** | Pod 수 자동 조절 | CPU/메모리 기반 확장 |
| **Namespace** | 클러스터 내 논리적 격리 | 환경 분리 (dev/prod) |

---

### Deployment & Service 예시

```yaml
# product-service-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: my-app
spec:
  replicas: 2                          # 2개 인스턴스
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: myorg/product-service:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "kubernetes"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:          # Secret에서 값 주입
                  name: db-secret
                  key: password
          envFrom:
            - configMapRef:            # ConfigMap 전체 주입
                name: product-config
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:               # Pod 재시작 기준
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:              # 트래픽 수신 준비 기준
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
---
# Service
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP       # ClusterIP: 내부 통신 / NodePort: 노드 포트 / LoadBalancer: 외부 LB
```

---

### ConfigMap & Secret

```yaml
# ConfigMap (일반 설정)
apiVersion: v1
kind: ConfigMap
metadata:
  name: product-config
data:
  SPRING_PROFILES_ACTIVE: "kubernetes"
  EUREKA_CLIENT_ENABLED: "false"         # K8s에서는 Eureka 불필요
  LOGGING_LEVEL_ROOT: "INFO"
  DB_HOST: "mongodb-service"
  DB_PORT: "27017"
---
# Secret (민감 데이터 - base64 인코딩)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  # echo -n 'mypassword' | base64
  password: bXlwYXNzd29yZA==
  username: YWRtaW4=
```

> [!warning] Secret 보안 주의사항
> Kubernetes Secret은 **base64 인코딩**이지 **암호화가 아닙니다**.  
> 실제 보안을 위해서는:
> - etcd 암호화 활성화
> - HashiCorp Vault + Vault Agent Injector 사용
> - AWS Secrets Manager / GCP Secret Manager 연동
> - RBAC으로 Secret 접근 제한

---

### Ingress (외부 트래픽 라우팅)

```yaml
# ingress.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: tls-secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /product(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: product-service
                port:
                  number: 80
          - path: /review(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: review-service
                port:
                  number: 80
```

---

### HPA (Horizontal Pod Autoscaler)

```yaml
# hpa.yml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # CPU 70% 초과 시 스케일 아웃
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

---

### Helm: K8s 패키지 매니저

```
Helm Chart 구조:
my-app/
├── Chart.yaml          # 차트 메타데이터
├── values.yaml         # 기본 값 (환경별 오버라이드 가능)
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── hpa.yaml
└── charts/             # 의존 차트
```

```yaml
# values.yaml
replicaCount: 2

image:
  repository: myorg/product-service
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

```bash
# Helm 기본 명령어
helm install my-app ./my-app-chart                    # 설치
helm install my-app ./my-app-chart -f values-prod.yaml  # 환경별 값 오버라이드
helm upgrade my-app ./my-app-chart --set image.tag=1.1.0  # 업그레이드
helm rollback my-app 1                                # 롤백
helm uninstall my-app                                 # 삭제
helm list                                             # 설치된 차트 목록
```

---

### Docker Compose vs Kubernetes 비교

| 항목 | Docker Compose | Kubernetes |
|------|---------------|------------|
| **목적** | 로컬 개발, 소규모 배포 | 프로덕션, 대규모 운영 |
| **확장성** | 수동 (--scale) | 자동 (HPA) |
| **자가 치유** | 제한적 (restart policy) | 완전한 자가 치유 |
| **롤링 업데이트** | 불편 | 기본 지원 |
| **로드밸런싱** | 기본 DNS 라운드로빈 | 고급 LB, 서비스 메시 |
| **설정 관리** | .env 파일 | ConfigMap, Secret |
| **학습 곡선** | 낮음 | 높음 |
| **운영 복잡도** | 낮음 | 높음 |
| **적합한 환경** | 개발, CI/CD 테스트 | 프로덕션, 클라우드 |

### K8s에서 Spring Cloud Gateway 대체

```
Docker Compose 환경:
Client → Spring Cloud Gateway → 각 서비스

Kubernetes 환경:
Client → Ingress Controller (Nginx/Traefik) → 각 서비스 Service

K8s에서는 Ingress가 Gateway의 라우팅 역할을 대체할 수 있습니다.
단, JWT 검증 등 비즈니스 로직은 Gateway 또는 Istio에서 처리합니다.
```

---

## 관련 개념

- [[01-MSA-기초-SpringBoot|MSA 기초 & Spring Boot]]
- [[02-서비스디스커버리-Eureka|서비스 디스커버리 - Eureka]]
- [[03-게이트웨이-구성관리|API 게이트웨이 & 구성 관리]]
- [[04-탄력성-Resilience4j|탄력성 패턴 - Resilience4j]]
- [[06-시스템설계/05-컨테이너-오케스트레이션|컨테이너 오케스트레이션]]
- [[10-카프카/01-카프카-기초|카프카 (비동기 메시징)]]
