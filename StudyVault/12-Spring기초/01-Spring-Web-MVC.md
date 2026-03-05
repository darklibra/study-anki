---
tags:
  - spring
  - spring-mvc
  - web
  - controller
  - thymeleaf
  - validation
  - dispatcherservlet
source_pdf: Spring기초
part: 12
keywords:
  - DispatcherServlet
  - HandlerMapping
  - ViewResolver
  - Controller
  - RestController
  - RequestMapping
  - Thymeleaf
  - BindingResult
  - ExceptionHandler
  - ControllerAdvice
---

# Spring Web MVC

## 개요

Spring Web MVC는 프론트 컨트롤러 패턴을 구현한 웹 프레임워크다. 모든 HTTP 요청은 **DispatcherServlet** 하나가 중앙에서 받아 적절한 핸들러(Controller)로 위임한다.

---

## @Controller vs @RestController

| 항목 | @Controller | @RestController |
|------|-------------|-----------------|
| 기본 역할 | View 이름 반환 (HTML 렌더링) | HTTP 응답 바디에 객체 직렬화 |
| 내부 구성 | @Component | @Controller + @ResponseBody |
| 반환 타입 기본 처리 | ViewResolver가 View 탐색 | MessageConverter가 JSON/XML 변환 |
| @ResponseBody 필요 여부 | 각 메서드에 명시 필요 | 불필요 (클래스 레벨 적용) |
| 주요 사용 사례 | SSR(Server Side Rendering), Thymeleaf | REST API |

```java
// @Controller — 뷰 이름을 반환
@Controller
public class PageController {
    @GetMapping("/home")
    public String home(Model model) {
        model.addAttribute("message", "안녕하세요");
        return "home"; // ViewResolver -> templates/home.html
    }
}

// @RestController — 객체를 JSON으로 반환
@RestController
@RequestMapping("/api/users")
public class UserApiController {
    @GetMapping("/{id}")
    public UserDto getUser(@PathVariable Long id) {
        return userService.findById(id); // JSON 직렬화
    }
}
```

> [!important] 핵심 차이
> `@Controller`는 문자열을 반환하면 **뷰 이름**으로 해석한다. `@RestController`는 문자열조차 HTTP 응답 바디 그대로 전송된다. 객체를 반환하면 `HttpMessageConverter`(기본: Jackson)가 JSON으로 변환한다.

---

## 요청 매핑 어노테이션

### @RequestMapping (기본 매핑)

```java
@RequestMapping(value = "/users", method = RequestMethod.GET)
public List<User> getUsers() { ... }
```

### HTTP 메서드별 단축 어노테이션

| 어노테이션 | HTTP 메서드 | 주요 사용 |
|-----------|------------|---------|
| `@GetMapping` | GET | 조회 |
| `@PostMapping` | POST | 생성 |
| `@PutMapping` | PUT | 전체 수정 |
| `@PatchMapping` | PATCH | 부분 수정 |
| `@DeleteMapping` | DELETE | 삭제 |

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @GetMapping                         // GET /api/products
    public List<Product> list() { ... }

    @GetMapping("/{id}")                // GET /api/products/1
    public Product detail(@PathVariable Long id) { ... }

    @PostMapping                        // POST /api/products
    public Product create(@RequestBody ProductRequest req) { ... }

    @PutMapping("/{id}")               // PUT /api/products/1
    public Product update(@PathVariable Long id,
                          @RequestBody ProductRequest req) { ... }

    @DeleteMapping("/{id}")            // DELETE /api/products/1
    public void delete(@PathVariable Long id) { ... }
}
```

---

## 파라미터 바인딩 어노테이션

### @PathVariable — URL 경로 변수

```java
@GetMapping("/orders/{orderId}/items/{itemId}")
public OrderItem getItem(
    @PathVariable Long orderId,
    @PathVariable("itemId") Long itemId) { ... }
```

### @RequestParam — 쿼리 파라미터 / Form 데이터

```java
// GET /search?keyword=spring&page=1&size=10
@GetMapping("/search")
public Page<Post> search(
    @RequestParam String keyword,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(required = false) String category) { ... }
```

### @RequestBody — HTTP 요청 바디 (JSON → 객체)

```java
@PostMapping("/users")
public ResponseEntity<User> create(
    @RequestBody @Valid UserCreateRequest request) { ... }
// Content-Type: application/json 필요
```

### @ResponseBody — 반환값을 HTTP 응답 바디로

```java
@Controller
public class HybridController {
    @GetMapping("/page")
    public String viewPage() { return "page"; }   // View 반환

    @ResponseBody
    @GetMapping("/data")
    public DataDto getData() { return new DataDto(); }  // JSON 반환
}
```

### @ModelAttribute — Form 데이터 → 객체 바인딩

```java
@PostMapping("/register")
public String register(@ModelAttribute @Valid UserForm form,
                       BindingResult result) {
    if (result.hasErrors()) return "registerForm";
    userService.register(form);
    return "redirect:/login";
}
```

### Model, ModelAndView

```java
// Model: 뷰에 데이터만 전달
@GetMapping("/profile")
public String profile(Model model) {
    model.addAttribute("user", userService.currentUser());
    return "profile";
}

// ModelAndView: 뷰 이름과 데이터를 함께 반환
@GetMapping("/dashboard")
public ModelAndView dashboard() {
    ModelAndView mav = new ModelAndView("dashboard");
    mav.addObject("stats", statsService.getStats());
    return mav;
}
```

---

## Form 유효성 검증

### Bean Validation 어노테이션

```java
public class UserCreateRequest {
    @NotNull(message = "이름은 필수입니다")
    @Size(min = 2, max = 20)
    private String name;

    @NotBlank
    @Email
    private String email;

    @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d).{8,}$",
             message = "비밀번호는 영문+숫자 8자 이상")
    private String password;

    @Min(0) @Max(150)
    private int age;
}
```

### Controller에서 검증 처리

```java
@PostMapping("/users")
public String createUser(@Valid @ModelAttribute UserCreateRequest req,
                         BindingResult result,
                         Model model) {
    if (result.hasErrors()) {
        // 필드별 에러 확인
        result.getFieldErrors().forEach(e ->
            log.error("필드: {}, 메시지: {}", e.getField(), e.getDefaultMessage()));
        return "userForm";   // 폼 페이지로 돌아감
    }
    userService.create(req);
    return "redirect:/users";
}
```

> [!tip] @Valid vs @Validated
> - `@Valid` : Bean Validation 표준 (javax/jakarta)
> - `@Validated` : Spring 전용, **그룹 검증** 지원
> - `BindingResult`는 반드시 검증 대상 파라미터 **바로 다음**에 위치해야 한다.

---

## Thymeleaf 템플릿

### 주요 속성

| 속성 | 설명 | 예시 |
|------|------|------|
| `th:text` | 텍스트 출력 (XSS 이스케이프) | `th:text="${user.name}"` |
| `th:utext` | 이스케이프 없이 HTML 출력 | `th:utext="${content}"` |
| `th:each` | 반복 렌더링 | `th:each="item : ${items}"` |
| `th:if` / `th:unless` | 조건부 렌더링 | `th:if="${user != null}"` |
| `th:href` | URL 링크 | `th:href="@{/users/{id}(id=${u.id})}"` |
| `th:action` | Form action URL | `th:action="@{/register}"` |
| `th:object` | Form 바인딩 객체 | `th:object="${userForm}"` |
| `th:field` | 폼 필드 바인딩 | `th:field="*{name}"` |
| `th:errors` | 검증 에러 출력 | `th:errors="*{email}"` |

```html
<!-- 전형적인 Thymeleaf 폼 -->
<form th:action="@{/register}" th:object="${userForm}" method="post">
    <input type="text" th:field="*{name}" />
    <span th:errors="*{name}" class="error"></span>

    <input type="email" th:field="*{email}" />
    <span th:errors="*{email}" class="error"></span>

    <button type="submit">등록</button>
</form>

<!-- 목록 렌더링 -->
<ul>
    <li th:each="user, stat : ${users}">
        <span th:text="${stat.index + 1}">1</span>.
        <a th:href="@{/users/{id}(id=${user.id})}"
           th:text="${user.name}">홍길동</a>
        <span th:if="${user.admin}" class="badge">관리자</span>
    </li>
</ul>
```

---

## 예외 처리

### @ExceptionHandler — 컨트롤러 단위 예외 처리

```java
@Controller
public class UserController {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                             .body(new ErrorResponse(ex.getMessage()));
    }
}
```

### @ControllerAdvice — 전역 예외 처리

```java
@RestControllerAdvice  // @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleValidation(MethodArgumentNotValidException ex) {
        List<FieldError> errors = ex.getBindingResult().getFieldErrors();
        return new ErrorResponse("VALIDATION_FAILED", buildErrors(errors));
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleGeneral(Exception ex) {
        log.error("처리되지 않은 예외", ex);
        return new ErrorResponse("INTERNAL_ERROR", ex.getMessage());
    }
}
```

### @ResponseStatus

```java
@ResponseStatus(HttpStatus.NOT_FOUND)  // 이 예외 발생 시 404 응답
public class UserNotFoundException extends RuntimeException {
    public UserNotFoundException(Long id) {
        super("사용자를 찾을 수 없습니다: " + id);
    }
}
```

> [!warning] @ControllerAdvice 우선순위
> - 여러 `@ControllerAdvice`가 있을 때 `@Order` 또는 `Ordered` 인터페이스로 우선순위 지정
> - `@ExceptionHandler`는 가장 구체적인 예외 타입이 우선 매칭된다

---

## Spring MVC 요청 처리 흐름

```
HTTP 요청
    │
    ▼
┌─────────────────────────┐
│    DispatcherServlet    │  ← Front Controller (모든 요청 진입점)
│    (서블릿 컨테이너)      │
└───────────┬─────────────┘
            │ 1. Handler 조회
            ▼
┌─────────────────────────┐
│     HandlerMapping      │  ← URL + HTTP Method → Handler(Controller) 매핑
│  RequestMappingHandler  │    (@RequestMapping 정보 기반)
│       Mapping           │
└───────────┬─────────────┘
            │ 2. Handler 반환
            ▼
┌─────────────────────────┐
│   HandlerAdapter        │  ← Handler 실행 방법 추상화
│ RequestMappingHandler   │    (파라미터 바인딩, 반환값 처리)
│       Adapter           │
└───────────┬─────────────┘
            │ 3. Controller 호출
            ▼
┌─────────────────────────┐
│      Controller         │  ← 비즈니스 로직 처리
│  (+ Interceptor 체인)   │    Service 호출, Model 채움
└───────────┬─────────────┘
            │ 4. ModelAndView 반환
            ▼
┌─────────────────────────┐
│   ViewResolver          │  ← 뷰 이름 → 실제 View 객체 탐색
│ (ThymeleafViewResolver) │    예: "home" → templates/home.html
└───────────┬─────────────┘
            │ 5. View 렌더링
            ▼
┌─────────────────────────┐
│       View              │  ← 모델 데이터 + 템플릿 → HTML
│   (Thymeleaf, JSP)      │
└───────────┬─────────────┘
            │ 6. HTTP 응답
            ▼
        클라이언트

※ @RestController의 경우: ViewResolver 단계 생략
  HandlerAdapter가 HttpMessageConverter(Jackson)로 직접 JSON 직렬화 후 응답
```

> [!tip] DispatcherServlet의 역할
> - `HandlerMapping`: URL → Handler 탐색
> - `HandlerAdapter`: Handler 실행 전/후 공통 처리 (파라미터 바인딩, `@Valid` 처리)
> - `ViewResolver`: 뷰 이름 → View 객체 변환
> - `HandlerExceptionResolver`: 예외 처리 위임

---

## Interceptor vs Filter

| 항목 | Filter (서블릿) | Interceptor (Spring MVC) |
|------|----------------|--------------------------|
| 등록 위치 | 서블릿 컨테이너 | Spring MVC DispatcherServlet |
| 적용 범위 | 모든 요청 | DispatcherServlet 이후 요청 |
| Spring Bean 접근 | 어려움 | 쉬움 |
| 메서드 | doFilter() | preHandle(), postHandle(), afterCompletion() |
| 주요 사용 | 인코딩, CORS, 보안 | 인증, 로깅, 권한 체크 |

---

## Related Concepts

- [[02-Spring-Data-JPA]] — JPA, Repository 패턴
- [[03-Spring-Config-Testing]] — 테스트, @WebMvcTest
- [[04-Spring-REST-Messaging]] — REST API, ResponseEntity
- [[05-Spring-AOP]] — AOP, 트랜잭션, 로깅
