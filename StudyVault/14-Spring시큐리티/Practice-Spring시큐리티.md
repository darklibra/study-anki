---
tags:
  - spring-security
  - practice
  - authentication
  - authorization
source_pdf: 스프링 시큐리티 인 액션.pdf
---

# Practice — Spring Security 연습 문제

---

## Q1. Spring Security 인증 흐름을 순서대로 설명하라.

HTTP 요청이 들어왔을 때, `UsernamePasswordAuthenticationFilter`에서 컨트롤러까지 도달하는 과정을 설명하라.

> [!answer]- 정답 보기
> 1. HTTP 요청 → `SecurityFilterChain` 순회
> 2. `UsernamePasswordAuthenticationFilter`가 인증 시도 → `UsernamePasswordAuthenticationToken` 생성
> 3. `AuthenticationManager` (`ProviderManager`)에 위임
> 4. `AuthenticationProvider` (`DaoAuthenticationProvider`)가 `UserDetailsService.loadUserByUsername()` 호출
> 5. `PasswordEncoder.matches()`로 비밀번호 검증
> 6. 성공 → `SecurityContextHolder`에 `Authentication` 저장
> 7. `AuthorizationFilter`가 권한 검사 통과 후 컨트롤러 진입

---

## Q2. `@PreAuthorize`와 `@PostAuthorize`의 차이점은?

두 어노테이션이 실행되는 시점과 각각 어떤 상황에 적합한지 설명하라.

> [!answer]- 정답 보기
> - `@PreAuthorize`: **메서드 실행 전** 권한 검사. 권한이 없으면 메서드를 호출하지 않고 `AccessDeniedException` 발생.
>   - 적합한 경우: 역할 기반 접근 제어, 파라미터 기반 소유권 검사
> - `@PostAuthorize`: **메서드 실행 후** 반환값 기반 권한 검사. `returnObject` 변수로 반환값 참조.
>   - 적합한 경우: 데이터를 먼저 조회한 후 조회된 데이터의 소유자 확인
>
> ```java
> // 실행 전 - 관리자 또는 본인만
> @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
> public User getUser(String username) { ... }
>
> // 실행 후 - 반환된 문서의 소유자 확인
> @PostAuthorize("returnObject.owner == authentication.name")
> public Document getDocument(Long id) { ... }
> ```

---

## Q3. CSRF 공격이란 무엇이며, REST API에서 CSRF를 비활성화해도 안전한 이유는?

> [!answer]- 정답 보기
> **CSRF(Cross-Site Request Forgery)**: 이미 인증된 사용자를 공격자가 만든 악성 페이지로 유도하여, 사용자 모르게 요청을 위조하는 공격. 브라우저가 쿠키를 자동으로 전송하는 특성을 이용.
>
> **REST API에서 비활성화가 안전한 이유**:
> - JWT/Bearer Token 방식은 쿠키가 아닌 `Authorization` 헤더에 토큰을 담아 전송
> - 브라우저는 자동으로 커스텀 헤더를 추가하지 않음
> - 공격자 페이지에서 브라우저가 자동으로 `Authorization: Bearer {token}` 헤더를 추가할 수 없음
> - 따라서 위조된 요청에 유효한 인증 정보가 포함되지 않음
>
> ```java
> // REST API: CSRF 비활성화
> http.csrf(csrf -> csrf.disable())
>     .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
> ```

---

## Q4. CORS와 CSRF의 차이점을 설명하라. 독립적으로 설정해야 하는 이유는?

> [!answer]- 정답 보기
> | 구분 | CORS | CSRF |
> |------|------|------|
> | 목적 | 브라우저의 Same-Origin 정책 우회 허용 | 세션 기반 인증 위조 방지 |
> | 보호 대상 | 모든 Cross-Origin 요청 | 상태 변경 요청 (POST/PUT/DELETE) |
> | 동작 위치 | 브라우저 + 서버 응답 헤더 | 서버 측 토큰 검증 |
> | 주요 설정 | `Access-Control-Allow-Origin` | CSRF 토큰 쿠키/헤더 |
>
> 둘은 독립적 메커니즘이므로 REST API에서 CSRF를 끄더라도 CORS는 올바른 Origin만 허용하도록 별도 설정해야 함.
>
> ```java
> http
>     .cors(cors -> cors.configurationSource(corsConfigurationSource())) // CORS 설정
>     .csrf(csrf -> csrf.disable()); // REST API는 CSRF 비활성화
> ```

---

## Q5. BCryptPasswordEncoder에서 동일한 비밀번호를 두 번 encode()하면 같은 해시가 나오는가? 이유는?

> [!answer]- 정답 보기
> **아니오. 매번 다른 해시가 생성됩니다.**
>
> 이유: BCrypt는 매 `encode()` 호출 시 **랜덤 salt(22자리 Base64)를 새로 생성**하여 해시에 포함합니다.
>
> ```
> encode("password") → "$2a$10$abc123(salt)XYZ(hash)"
> encode("password") → "$2a$10$def456(다른 salt)UVW(다른 hash)"
> ```
>
> 따라서 `matches()` 검증 시에는 저장된 해시에서 salt를 추출하여 입력 비밀번호와 조합 후 재계산하여 비교합니다. 이 방식으로 Rainbow Table 공격을 방어합니다.

---

## Q6. JWT 기반 인증에서 토큰이 탈취되었을 때의 문제점과 해결책은?

> [!answer]- 정답 보기
> **문제점**: JWT는 Stateless이므로 서버 측에서 토큰을 즉시 무효화할 방법이 없음. 서명만 유효하면 만료 전까지 계속 사용 가능.
>
> **해결책**:
> 1. **짧은 만료 시간**: Access Token을 15분~1시간으로 제한
> 2. **Refresh Token 사용**: Access Token 만료 시 Refresh Token(HttpOnly 쿠키)으로 재발급
> 3. **Refresh Token 블랙리스트/화이트리스트**: 서버에 Refresh Token 저장하여 강제 만료 가능
> 4. **Token Rotation**: Refresh Token 사용 시마다 새 Refresh Token 발급
> 5. **Redis를 이용한 블랙리스트**: 탈취된 JWT를 Redis에 등록하여 만료 전 차단

---

## Q7. Spring Security에서 `OncePerRequestFilter`를 사용하는 이유는?

> [!answer]- 정답 보기
> `GenericFilterBean`과 달리 `OncePerRequestFilter`는 **하나의 HTTP 요청에서 정확히 한 번만 실행됨을 보장**합니다.
>
> `GenericFilterBean`은 서블릿의 Forward나 Include 처리 시 동일 요청에서 여러 번 호출될 수 있습니다. JWT 필터처럼 인증을 처리하는 필터가 중복 실행되면 불필요한 DB 조회나 토큰 검증이 반복될 수 있습니다.
>
> ```java
> public class JwtFilter extends OncePerRequestFilter {
>     @Override
>     protected void doFilterInternal(HttpServletRequest request,
>                                     HttpServletResponse response,
>                                     FilterChain chain) throws ServletException, IOException {
>         // 한 요청에서 정확히 한 번만 실행
>         String token = extractToken(request);
>         if (token != null && jwtProvider.validate(token)) {
>             SecurityContextHolder.getContext()
>                 .setAuthentication(jwtProvider.getAuthentication(token));
>         }
>         chain.doFilter(request, response);
>     }
> }
> ```

---

## Q8. OAuth2 Authorization Code + PKCE 흐름에서 PKCE가 필요한 이유는?

> [!answer]- 정답 보기
> **PKCE(Proof Key for Code Exchange)**가 필요한 이유: Authorization Code를 가로채는 **중간자 공격(Code Interception Attack)**을 방지하기 위함입니다.
>
> **PKCE 없이 Authorization Code만 사용하는 경우의 취약점**:
> - 공격자가 리다이렉트 URL의 `code` 파라미터를 가로채면, 이를 사용하여 토큰 교환 가능
>
> **PKCE 동작**:
> 1. Client가 `code_verifier`(랜덤 문자열) 생성
> 2. `code_challenge = BASE64URL(SHA256(code_verifier))` 계산
> 3. /authorize 요청에 `code_challenge` 포함
> 4. /token 요청에 `code_verifier` 포함
> 5. Authorization Server가 `SHA256(code_verifier) == code_challenge` 검증
>
> 공격자는 `code`를 가로채도 `code_verifier`를 모르므로 토큰 발급 불가.

---

## Q9. `maximumSessions(1)`과 `maxSessionsPreventsLogin(true/false)`의 차이는?

> [!answer]- 정답 보기
> 두 설정 모두 동시 로그인 세션 수를 1개로 제한하지만, 새로운 로그인 시도 시 동작이 다릅니다.
>
> - `maxSessionsPreventsLogin(false)` (기본값): **기존 세션을 만료**시키고 새 로그인 허용 → 새 기기에서 로그인하면 기존 기기 세션 종료
> - `maxSessionsPreventsLogin(true)`: **새 로그인을 거부** → 기존 세션이 살아있는 한 다른 기기에서 로그인 불가
>
> ```java
> http.sessionManagement(session -> session
>     .maximumSessions(1)
>     .maxSessionsPreventsLogin(false) // 기존 세션 만료 (넷플릭스 방식)
>     // .maxSessionsPreventsLogin(true) // 새 로그인 거부
> );
> ```

---

## Q10. `hasRole("ADMIN")`과 `hasAuthority("ADMIN")`의 차이는?

> [!answer]- 정답 보기
> - `hasRole("ADMIN")`: `ROLE_ADMIN` 권한을 가진 사용자인지 확인. **`ROLE_` 접두사가 자동으로 추가됨**.
> - `hasAuthority("ADMIN")`: 정확히 `ADMIN` 문자열의 `GrantedAuthority`가 있는지 확인. 접두사 없음.
>
> ```java
> // 두 코드는 동일한 의미
> .hasRole("ADMIN")           // ROLE_ADMIN 권한 필요
> .hasAuthority("ROLE_ADMIN") // 정확히 "ROLE_ADMIN" 문자열 필요
>
> // 다른 의미
> .hasAuthority("ADMIN")      // 정확히 "ADMIN" 문자열 필요 (ROLE_ 접두사 없음)
> ```
>
> 실무에서는 역할(Role)과 권한(Authority)을 분리하여 사용하는 경우가 많습니다. `hasRole`은 역할 기반 접근제어(RBAC)에, `hasAuthority`는 세밀한 권한 제어에 사용합니다.

---

## Related Concepts

- [[01-인증-아키텍처]] — SecurityFilterChain, Authentication 흐름, PasswordEncoder
- [[02-권한부여-OAuth2]] — Method Security (@PreAuthorize), OAuth2, JWT
- [[03-필터체인-고급]] — OncePerRequestFilter, CSRF, CORS, 세션 관리
