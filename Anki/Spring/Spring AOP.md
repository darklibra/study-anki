---
tags:
  - spring
---
TARGET DECK: Spring

AOP는 {1:관점 지향 프로그래밍(Aspect-Oriented Programming)}으로, {1:횡단 관심사를 핵심 비즈니스 로직에서 분리하여 모듈화 하는 패러다임}
<!--ID: 1772211012804-->


**AOP 목적**
1. {1:코드 중복 제거}
2. {1:관심사 분리}
3. {1:유지보수성 향상}
4. {1:비즈니스 로직에 집중 가능}
<!--ID: 1772211012805-->


Spring AOP는 {1:프록시 패턴 기반}으로 {1:런타임에 프록시 객체를 생성하여 구현}
<!--ID: 1772211012806-->



Spring AOP 프록시 생성 방식
- {1:JDK Dynamic Proxy}: 인터페이스 기반 (인터페이스 구현 필수)
- {1:CGLIB}
	- 클래스 기반 (final 클래스에는 적용 불가)
	- Spring 기본 적용 
	- 상대적으로 빠름
<!--ID: 1772211012807-->



Spring AOP와 AspectJ 통합은 AspectJ의 {1:포인트컷 언어를 사용}하면서 Spring의 {1:위빙 메커니즘을 활용}하여 {1:타입 안전성}과 {1:컴파일 타임 검증} 제공
<!--ID: 1772211012808-->



**Spring AOP 용어**
- Aspect: {1:횡단 괌심사를 모듈화한 단위}
- Target: {1:Aspect가 적용되는 대상}
- Advice: {1:특정 시점에 실행될 구체적인 동작}
- Join Point: {1:Advice가 실행횔 수 있는 지점}
- Pointcut: {1:Advice를 적용할 Join Point를 선택하는 표현식}
- Weaving: {1:Aspect를 타겟 객체에 적용하는 과정}
- Advisor: {1:Pointcut과 Advice를 결합한 객체}
<!--ID: 1772211012809-->



Weaving의  3가지 시점
1. {1:컴파일 타임}
2. {1:로드 타임}
3. {1:런타임} (Spring AOP)
<!--ID: 1772211012810-->



Advice 타입은 {1:`@Before`}, {1:`@After`}, {1:`@AfterReturning`}, {1:`@AfterThrowing`}, {1:`@Around`}가 있다.
<!--ID: 1772211012811-->



**Advice 실행 순서(정상)**
1. {1:`@Around(before)`}
2. {1:`@Before`}
3. 메서드 실행
4. {1:`@AfterReturning`}
5. {1:`@After`}
6. {1:`@Around(after)`}
<!--ID: 1772211012812-->



**Advice 실행 순서(오류)**
1. {1:`@Around(before)`}
2. {1:`@Before`}
3. 메서드 실행 (예외 발생)
4. {1:`@AfterThrowing`}
5. {1:`@After`}
6. {1:`@Around(catch)`}
<!--ID: 1772211012813-->



프록시는 {1:외부에서의 호출만 가로채기} 때문에 내부 호출(this 사용)은 {1:AOP가 적용되지 않는다}.
<!--ID: 1772211012814-->



Spring AOP는 {1:public, protected} 만 적용되며, {1:private, final 클래스, final 메서드}에는 적용되지 않는다.
<!--ID: 1772211012815-->


Self-Invocation 문제를 피하려면 횡단 관심사를 {1:별도 Bean으로 분리해 그 빈을 주입}하거나, 불가피할 때 {2:ApplicationContext에서 자신의 프록시 빈을 주입해 self.validate()}처럼 호출해야 한다. `this.method()` 호출은 여전히 원본 객체를 타므로 {3:@Transactional/@Cacheable 같은 AOP가 적용되지 않는다}.
<!--ID: 1772688185893-->



