---
tags:
  - spring-security
  - authorization
  - oauth2
  - jwt
source_pdf: 스프링 시큐리티 인 액션.pdf
part: Chapter 8–16
keywords:
  - Method Security
  - @PreAuthorize
  - @PostAuthorize
  - OAuth2
  - Authorization Code
  - PKCE
  - JWT
---

# 02 권한부여와 OAuth2

---

## 1. 메서드 레벨 보안 (Method Security)

### 활성화

```java
@Configuration
@EnableMethodSecurity  // Spring Security 6+ (구: @EnableGlobalMethodSecurity)
public class MethodSecurityConfig { }
```

### 주요 어노테이션 비교

| 어노테이션 | 실행 시점 | 설명 | 예시 |
|-----------|-----------|------|------|
| `@PreAuthorize` | 메서드 **실행 전** | SpEL로 권한 검사. 실패 시 AccessDeniedException | `@PreAuthorize("hasRole('ADMIN')")` |
| `@PostAuthorize` | 메서드 **실행 후** | 반환값 기반 검사. `returnObject` 참조 가능 | `@PostAuthorize("returnObject.owner == authentication.name")` |
| `@PreFilter` | 메서드 **실행 전** | 컬렉션 파라미터 필터링. `filterObject` 사용 | `@PreFilter("filterObject.owner == authentication.name")` |
| `@PostFilter` | 메서드 **실행 후** | 반환 컬렉션 필터링. `filterObject` 사용 | `@PostFilter("filterObject.active == true")` |
| `@Secured` | 실행 전 | 역할 목록. SpEL 미지원. 레거시용 | `@Secured("ROLE_ADMIN")` |

### SpEL 표현식 주요 변수

```java
// authentication: 현재 Authentication 객체
@PreAuthorize("authentication.name == #username")

// principal: 현재 사용자 (UserDetails)
@PreAuthorize("principal.email == #email")

// hasRole / hasAuthority / hasAnyRole
@PreAuthorize("hasRole('ADMIN') or hasAuthority('READ_PRIVILEGE')")

// 파라미터 참조 (#변수명)
@PreAuthorize("#order.owner == authentication.name")
public void updateOrder(Order order) { }
```

### 실제 예시

```java
@Service
public class DocumentService {

    // 관리자 또는 본인만 접근 가능
    @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
    public Document findDocument(String username, Long id) { ... }

    // 반환된 문서의 owner가 현재 사용자인지 확인
    @PostAuthorize("returnObject.owner == authentication.name")
    public Document getDocument(Long id) { ... }

    // 리스트에서 본인 소유 문서만 남김
    @PostFilter("filterObject.owner == authentication.name")
    public List<Document> getAllDocuments() { ... }
}
```

---

## 2. OAuth2 개요

### OAuth2 역할

| 역할 | 설명 | 예시 |
|------|------|------|
| Resource Owner | 자원의 실제 소유자 (사용자) | 구글 계정 사용자 |
| Client | 자원에 접근하려는 앱 | 우리가 만드는 Spring 앱 |
| Authorization Server | 토큰 발급 서버 | Keycloak, Auth0, 구글 |
| Resource Server | 보호된 자원 서버 | 우리의 REST API |

### OAuth2 주요 Grant Type

| Grant Type | 사용 대상 | 특징 |
|-----------|-----------|------|
| Authorization Code + PKCE | 웹 앱, 모바일 앱 | 가장 안전. 코드 교환 후 토큰 발급 |
| Client Credentials | 서버-서버 | 사용자 없음. M2M 통신 |
| Implicit | SPA (레거시) | 토큰 직접 반환. **비권장** |
| Resource Owner Password | 신뢰 앱 (레거시) | ID/PW 직접 전달. **비권장** |

---

## 3. Authorization Code Flow + PKCE

### 전체 흐름 다이어그램

```
사용자          Client App         Authorization Server      Resource Server
  │                │                       │                       │
  │ 1. 로그인 요청 │                       │                       │
  │──────────────→│                       │                       │
  │               │ 2. code_challenge 생성│                       │
  │               │    (PKCE: SHA256)      │                       │
  │               │                       │                       │
  │               │ 3. /authorize?        │                       │
  │               │    response_type=code │                       │
  │               │    code_challenge=... │                       │
  │               │──────────────────────→│                       │
  │               │                       │ 4. 로그인 화면 표시    │
  │←──────────────────────────────────────│                       │
  │ 5. ID/PW 입력 │                       │                       │
  │──────────────────────────────────────→│                       │
  │               │ 6. authorization_code │                       │
  │               │←──────────────────────│                       │
  │               │                       │                       │
  │               │ 7. /token?            │                       │
  │               │    code=...           │                       │
  │               │    code_verifier=...  │                       │
  │               │──────────────────────→│                       │
  │               │ 8. access_token       │                       │
  │               │    refresh_token      │                       │
  │               │←──────────────────────│                       │
  │               │                       │                       │
  │               │ 9. API 요청           │                       │
  │               │    Authorization: Bearer {access_token}       │
  │               │──────────────────────────────────────────────→│
  │               │ 10. 응답              │                       │
  │               │←──────────────────────────────────────────────│
```

### PKCE (Proof Key for Code Exchange)

```
Client가 생성:
  code_verifier  = 랜덤 문자열 (43~128자)
  code_challenge = BASE64URL(SHA256(code_verifier))

1단계 (authorize 요청): code_challenge 전송
2단계 (token 요청):    code_verifier 전송
  → Authorization Server가 SHA256(code_verifier) == code_challenge 검증
  → 중간자 공격 방지: code를 가로채도 code_verifier 없으면 토큰 발급 불가
```

---

## 4. Spring Boot에서 OAuth2 Client 설정

### 의존성

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

### application.yml 설정

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - profile
              - email
          kakao:
            client-id: ${KAKAO_CLIENT_ID}
            client-secret: ${KAKAO_CLIENT_SECRET}
            client-authentication-method: client_secret_post
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/kakao"
            scope:
              - profile_nickname
              - account_email
        provider:
          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id
```

### SecurityFilterChain OAuth2 설정

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .oauth2Login(oauth2 -> oauth2
            .loginPage("/login")
            .defaultSuccessUrl("/dashboard")
            .userInfoEndpoint(userInfo -> userInfo
                .userService(customOAuth2UserService)  // 사용자 정보 처리
            )
        )
        .oauth2Client(Customizer.withDefaults());
    return http.build();
}
```

---

## 5. OAuth2 Resource Server (JWT 검증)

### 의존성

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

### Resource Server 설정

```java
@Bean
public SecurityFilterChain resourceServerFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .oauth2ResourceServer(oauth2 -> oauth2
            .jwt(jwt -> jwt
                .jwkSetUri("https://auth-server/.well-known/jwks.json")
            )
        );
    return http.build();
}
```

### JWT 구조

```
Header.Payload.Signature
  │        │        │
  │        │        └── HMAC-SHA256(header + "." + payload, secret) 또는 RSA 서명
  │        └── Base64URL({ "sub": "user1", "roles": ["ADMIN"], "exp": 1735689600 })
  └── Base64URL({ "alg": "RS256", "typ": "JWT" })
```

### JWT vs Opaque Token 비교

| 항목 | JWT | Opaque Token |
|------|-----|--------------|
| 검증 방식 | 서명 검증 (로컬) | Introspection Endpoint 호출 |
| 서버 부하 | 낮음 | 높음 (매 요청 검증) |
| 토큰 폐기 | 어려움 (만료 대기) | 즉시 폐기 가능 |
| 페이로드 | 클레임 포함 | 불투명 (서버만 해석) |
| 권장 용도 | 마이크로서비스 간 통신 | 단일 서버, 높은 보안 요구 |

> [!warning] JWT 보안 주의사항
> - JWT는 서버측에서 즉시 폐기가 어렵습니다. 만료 시간(`exp`)을 짧게 설정하고(예: 15분), Refresh Token으로 갱신하는 전략을 사용하세요.
> - Refresh Token은 반드시 HttpOnly 쿠키로 전달하고, 서버 측에서 저장/관리해야 합니다.
> - `alg: none` 공격: JWT 헤더의 `alg` 필드를 검증하는지 확인해야 합니다.

---

## 6. 핵심 요약

```
OAuth2 Grant Type 선택 기준:
  - 사용자 있는 웹/모바일 앱 → Authorization Code + PKCE
  - 서버 간 통신 (M2M)      → Client Credentials
  - 레거시만 유지             → 나머지 타입 (권장하지 않음)

Method Security:
  @PreAuthorize  → 실행 전 권한 검사 (가장 일반적)
  @PostAuthorize → 반환값 기반 검사 (소유권 확인)
  @PreFilter     → 입력 컬렉션 필터
  @PostFilter    → 반환 컬렉션 필터
```

## Related Notes

- [[01-인증-아키텍처]] — SecurityFilterChain, PasswordEncoder
- [[03-필터체인-고급]] — CSRF, CORS, Custom Filter
- [[Practice-Spring시큐리티]] — 연습 문제
