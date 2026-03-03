---
tags:
  - spring
---
TARGET DECK: Spring

Spring IoC(Inversion of Control)는 {1:객체의 생명주기 관리 권한}을 개발자가 아닌 {1:Spring Container에 위임}하는 원칙
<!--ID: 1772211012779-->



**Spring IoC 핵심 프로세스**
1. {1:객체 생성 및 관리}: {2:ApplicationContext가 Bean 생성/관리}
2. {1:의존성 관리}: {2:의존성 주입}
3. {1:제어 흐름 역전}: {2:프레임워크가 실행 흐름과 생명주기 제어}
<!--ID: 1772211012780-->



**Spring IoC 이점**
1. {1:관심사 분리}:  개발자가 {2:비즈니스 로직에 집중 가능}
2. {1:유연성}: {2:구현체 교체} 용이
3. {1:테스트 용이성}: Mock {2:객체 주입 가능}
4. {1:결합도 감소}: 객체 간 {2:느슨한 결합}
<!--ID: 1772211012781-->



**IoC 구현 패턴**
- {1:Service Locator}
- {1:Factory Pattern}
- {1:Abstract Factory}
- {1:Strategy Pattern}
- {1:Template Method}
- {1:Dependency Injection}
<!--ID: 1772211012782-->



ApplicationContext는 Spring IoC {1:Container 핵심 인터페이스}
<!--ID: 1772211012783-->



**ApplicationContext 주요 기능**
- Bean {1:생성 및 생명 주기 관리}
- {1:의존성 주입 처리}
- {1:이벤트 발행}
- {1:AOP 적용}
- {1:국제화 지원}
<!--ID: 1772211012784-->



**BeanFactory와 ApplicationContext 차이**
- 범위
	- BeanFactory: Bean {1:생성/조회, 기본 기능}
	- ApplicationContext: {1:BeanFactory 확장, 추가 기능}
- 기능
	- BeanFactory: 최소
	- ApplicationContext: {1:메시징}, {1:이벤트}, {1:AOP}, {1:국제화}
<!--ID: 1772211012785-->



DI(Dependency Injection)은 {1:객체가 필요한 의존성을 외부에서 주입받는 패턴}
<!--ID: 1772211012786-->


IoC vs DI
- {1:DI는 IoC를 실현하는 방법 중 하나}
<!--ID: 1772211012787-->



**DI가 없다면?**
- {1:강한 결합}
- {1:유지보수 어려움}
- {1:테스트 어려움}
- {1:유연성 부족}
<!--ID: 1772211012788-->



**생성자 주입(Constructor Injection) 장점**
- {1:final 키워드로 불변성 보장}
-  {1:NPE 방지(필수 의존성 보장)}
- {1:순환 참조 조기 발견}
- {1:테스트 용이(명시적 의존성)}
<!--ID: 1772211012789-->



필드 주입(Field Injection) 단점
- {1:불변성 보장 불가(final 사용 불가)}
- {1:NPE 가능성(주입 실패 시)}
- {1:테스트 어려움 (Refelection 필요)}
- {1:순환 참조 런타임 발견}
- {1:프레임워크 의존성 증가}
<!--ID: 1772211012790-->



Setter 주입(Setter Injection) 단점
- {1:불변성 보장 불가}
- {1:NPE 가능성}
<!--ID: 1772211012791-->



DI의 3가지 조건
1. {1:인터페이스 의존}
	- 런타임 의존관계가 클래스 코드에 나타나지 않음
	- 인터페이스에만 의존
2. {1:제 3자 주입}
	- 컨테이너/팩토리가 런타임 의존관계 결정
3. {1:외부 제공}
	- 의존성이 외부 주입으로 제공
	- 내부에서 직접 생성하지 않음
<!--ID: 1772211012792-->



Spring Bean은 {1:Spring IoC Container가 관리하는 객체}
<!--ID: 1772211012793-->



`@Bean`과 `@component` 차이는?
|항목|`@Component`|`@Bean`|
|---|---|---|
|사용 위치|{1:클래스 선언부}|{1:`@Configuration 클래스 내 메서드}|
|등록 방법|{1:컴포넌트 스캔}, {2:자동 등록}|{1:수동 등록}|
|사용 시점|{1:직접 작성한 클래스}|{1:외부 라이브러리}, {2:복잡한 초기화}|
|제어 수준|{1:낮음}|{1:높음} (커스터마이징)|
<!--ID: 1772211012794-->



**Prototype Bean 특징**
- Container가 {1:생성 후 관리하지 않음}
- 소멸 메서드 {1:호출 안됨}
- Singleton Bean이 Prototype Bean을 {1:주입 받으면 새 인스턴스를 받지 못함}
	- {2:`@Lookup` 메서드 사용}
	- {2:`ObjectProvider<T>` 사용}
	- {2:`ApplicationContext.getBean()` 사용}
<!--ID: 1772211012795-->



**Spring Bean 생명주기**
1. {1:Bean 인스턴스화}: 생성자 호출
2. {1:의존성 주입}: Setter, Field Injection
3. {1:초기화 전 콜백}: BeanPostProcessor.postProcessBeforeInitialization
4. {1:초기화 콜백}
	- {2:`@PostConstruct` 메서드}
	- {2:InitializingBean.afterPropertiesSet()}
	- {2:@Bean(initMethod="init")}
5. {1:초기화 후 콜백}: {2:BeanPostProcessor.postProcessAfterInitialization}
6. {1:사용 단계}
7. {1:소멸 전 콜백}
	1. {2:`@PreDestroy` 메서드}
	2. {2:DisposableBean.destroy()}
	3. {2:`@Bean(destroyMethod="cleanup")`}
<!--ID: 1772211012796-->



**BeanDefinition 포함 정보**
- {1:Bean 클래스 이름}
- {1:Scope}
- {1:생성자 인자}
- {1:프로퍼티 값}
- {1:초기화,소멸 메서드}
- {1:Lazy 초기화 여부}

Bean 순환 참조는 {1:두 Bean이 서로를 의존하는 상황} 이며, {1:설계 개선}, {1:`@Lazy` 사용}, {1:`Setter Injection` 으로 변경} 하여 해결 가능.
<!--ID: 1772211012797-->



`@Lazy` 어노테이션은 Bean 생성을 {1:실제 사용 시점까지 지연}
<!--ID: 1772211012798-->



`@Autowired` 동작 원리
1. {1:`BeanPostProcessor`}: {2:AutowiredAnnotationBeanPostProcessor가 처리}
2. {1:타입 매칭}: 주입할 Bean을 {2:타입으로 검색}
3. {1:후보 선정}
4. {1:주입 실행}: {2:Reflection으로 필드/메서드에 주입}
<!--ID: 1772211012799-->



`@Autowired` 매칭 우선순위
1. {1:타입 매칭}
2. {1:`@Qualifier` 확인}
3. {1:`@Primary` Bean 선택}
4. {1:필드명/파라미터명으로 Bean 이름 매칭}
<!--ID: 1772211012800-->


BeanDefinition 이란 Spring이 {1:Bean을 생성하기 위해 사용하는 메타 데이터}.
<!--ID: 1772211012801-->


**Spring Bean Score**
- {1:Singleton}: {2:기본, 애플리케이션 당 하나의 인스턴스}
- {1:Prototype}: {2:요청마다 새 인스턴스 생성}
- {1:Request}: {2:HTTP 요청당 하나의 인스턴스}
- {1:Session}: {2:HTTP 세션당 하나의 인스턴스}
- {1:Application}: {2:ServletContext당 하나의 인스턴스}
- {1:WebSocket}: {2:WebSocket 생명주기당 하나의 인스턴스}
<!--ID: 1772211012802-->



**Singleton Bean 특징**
- {1:메모리 효율적}
- {1:상태 관리 금지}: {2:필드에 상태 저장 시 동시성 문제 발생}
- {1:Thread-safe 설계}: {2:공유 자원 접근 시 동기화 필요}
- {1:불변 객체 권장}.
<!--ID: 1772211012803-->


