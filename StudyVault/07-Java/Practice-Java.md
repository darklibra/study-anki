---
tags:
  - java
  - practice
  - interview-prep
source_pdf: 기본기가 탄탄한 자바 개발자.pdf
keywords: java, jvm, gc, jit, concurrency, record, sealed, jpms
---

# Java 연습 문제

## 관련 개념 노트
- [[01-모던자바-언어기능]]
- [[02-자바모듈시스템]]
- [[03-클래스로딩과바이트코드]]
- [[04-동시성기초-JMM]]
- [[05-동시성라이브러리]]
- [[06-GC와성능최적화]]

---

## 섹션 1: 모던 Java 언어 기능

### Q1. record와 일반 클래스의 차이점을 설명하세요.

> [!answer]- 정답 보기
> **Record**
> - `final class`로 자동 생성 (상속 불가)
> - `java.lang.Record` 확장
> - 컴포넌트 필드는 `private final`
> - 자동 생성: `equals()`, `hashCode()`, `toString()`, accessor 메서드
> - `invokedynamic`으로 구현 (컴파일 타임 코드 생성 최소화)
> - 컴팩트 생성자로 검증 로직 추가 가능
>
> **차이점**
> - record는 상속 불가, 필드 추가 불가
> - record accessor는 `get` 접두사 없음: `order.units()` (not `getUnits()`)
> - record는 불변 데이터 운반에 최적

### Q2. sealed interface와 abstract class의 차이점은?

> [!answer]- 정답 보기
> | 구분 | sealed interface | abstract class |
> |------|-----------------|----------------|
> | 구현체 제한 | `permits`로 명시 | 제한 없음 |
> | 상태 | 없음 | 필드 가능 |
> | 다중 구현 | 가능 | 불가 |
> | exhaustive switch | 컴파일러 보장 | 불가 |
>
> Sealed + Record 조합 → 대수적 데이터 타입 표현 가능
> switch 타입 패턴에서 `default` 없이 망라성 검사 가능

### Q3. 다음 코드의 문제점은?
```java
var list = List.of(1, 2, 3);
var map = new HashMap<>();
map.put("key", list);
```

> [!answer]- 정답 보기
> `var map = new HashMap<>()` → 타입 추론이 `HashMap<Object, Object>`로 됨
> → `map.put("key", list)`는 가능하지만 타입 안전성 없음
> → 명시적 타입: `var map = new HashMap<String, List<Integer>>()`
> 또는 `Map<String, List<Integer>> map = new HashMap<>()`

### Q4. switch 표현식에서 `yield`가 필요한 경우는?

> [!answer]- 정답 보기
> 화살표(`->`) 형태에서는 `yield` 불필요 — 표현식이 값이 됨
> ```java
> case 1 -> "one";  // yield 불필요
> ```
> 블록 형태(`{ }`)에서는 `yield`로 값 반환
> ```java
> default -> {
>     String result = compute();
>     yield result.toUpperCase();  // 필수!
> }
> ```

---

## 섹션 2: 클래스 로딩 & 바이트코드

### Q5. ClassNotFoundException과 NoClassDefFoundError의 차이점은?

> [!answer]- 정답 보기
> **ClassNotFoundException** (checked exception)
> - 클래스를 로드하려 할 때 classpath에서 찾지 못한 경우
> - `Class.forName()`, `ClassLoader.loadClass()` 등에서 발생
>
> **NoClassDefFoundError** (Error)
> - 컴파일 시에는 클래스가 있었지만 런타임에 없거나
> - 클래스 초기화(`<clinit>`) 중 예외 발생으로 초기화 실패
> - 이후 같은 클래스 참조 시 발생
>
> **핵심 차이**: CNFE는 "없음", NCDFE는 "초기화 실패"

### Q6. `invokedynamic`은 무엇이고 Java에서 어떻게 사용되나요?

> [!answer]- 정답 보기
> `invokedynamic`은 Java 7에서 추가된 바이트코드로, 메서드 디스패치를 런타임에 동적으로 결정함.
>
> **사용 사례**:
> - **람다 표현식** — 람다를 함수형 인터페이스로 변환
> - **record** — `toString()`, `equals()`, `hashCode()` 구현
> - **문자열 연결** — Java 9+에서 `+` 연산자
>
> 장점: 컴파일 시 구체적 구현 결정 불필요 → JVM이 런타임에 최적화 가능

### Q7. synchronized 블록과 synchronized 메서드의 바이트코드 차이는?

> [!answer]- 정답 보기
> **synchronized 블록**
> ```
> monitorenter  (lock 획득)
> ... 코드 ...
> monitorexit   (lock 해제)
> ```
> 예외 시에도 monitorexit 실행되도록 exception table에 handler 추가
>
> **synchronized 메서드**
> - 메서드 선언에 `ACC_SYNCHRONIZED` 플래그
> - 바이트코드 내에 monitor 명령어 없음
> - JVM이 메서드 진입/종료 시 자동으로 모니터 획득/해제

---

## 섹션 3: 동시성 기초 & JMM

### Q8. 다음 코드의 문제점과 해결책은?
```java
class Counter {
    private int count = 0;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

> [!answer]- 정답 보기
> **문제**: `count++`는 원자적이지 않음 (읽기 + 증가 + 쓰기)
> 멀티스레드 환경에서 Lost Update 발생
>
> **해결책 1**: `synchronized`
> ```java
> public synchronized void increment() { count++; }
> public synchronized int getCount() { return count; }
> ```
>
> **해결책 2**: `AtomicInteger` (더 효율적)
> ```java
> private AtomicInteger count = new AtomicInteger(0);
> public void increment() { count.incrementAndGet(); }
> public int getCount() { return count.get(); }
> ```

### Q9. Deadlock이 발생하는 조건과 해결법을 설명하세요.

> [!answer]- 정답 보기
> **Coffman 4가지 조건** (모두 충족 시 deadlock)
> 1. 상호 배제 — 자원은 한 스레드만 사용
> 2. 점유 대기 — 자원 보유 중 다른 자원 대기
> 3. 비선점 — 강제 자원 회수 불가
> 4. 순환 대기 — A→B, B→A 형태
>
> **해결책**
> - **일관된 잠금 순서** (가장 실용적): ID 기준 정렬 후 획득
> - **tryLock + timeout**: 실패 시 모든 lock 해제 후 재시도
> - **Lock 계층화**: 높은 계층 lock을 먼저 획득하는 규칙

### Q10. `volatile`과 `synchronized`의 차이를 비교하세요.

> [!answer]- 정답 보기
> | 구분 | volatile | synchronized |
> |------|---------|-------------|
> | 가시성 | O | O |
> | 원자성 | X (단순 read/write만) | O |
> | 상호 배제 | X | O |
> | 성능 | 빠름 | 느림 (lock 오버헤드) |
> | 용도 | 단순 플래그, 상태 신호 | 복합 연산, 임계 구역 |
>
> `volatile`은 "보임"만 보장, 복합 연산(`i++`)에는 불충분

---

## 섹션 4: JDK 동시성 라이브러리

### Q11. `BlockingQueue`에서 `put()`/`take()` vs `offer()`/`poll()`의 차이는?

> [!answer]- 정답 보기
> | 메서드 | 큐 가득참/빈 경우 | 반환값 |
> |--------|-----------------|--------|
> | `put(e)` | 블록 (무한 대기) | void |
> | `offer(e)` | false 반환 (즉시) | boolean |
> | `offer(e, t, unit)` | 타임아웃 후 false | boolean |
> | `take()` | 블록 (무한 대기) | T |
> | `poll()` | null 반환 (즉시) | T or null |
> | `poll(t, unit)` | 타임아웃 후 null | T or null |
>
> 생산자-소비자 패턴: `put()`/`take()` → back pressure 자동 적용
> 종료 패턴: `poll(5s)` → timeout 시 종료 조건 확인 가능

### Q12. `ExecutorService.shutdown()`과 `shutdownNow()`의 차이는?

> [!answer]- 정답 보기
> **`shutdown()`**
> - 새 작업 제출 거부
> - 이미 제출된 작업은 모두 완료 후 종료
> - Graceful shutdown
>
> **`shutdownNow()`**
> - 새 작업 제출 거부
> - 실행 중인 작업에 interrupt() 호출
> - 대기 중인 작업 목록 반환
> - 즉시 종료 시도 (보장 아님 — interrupt 무시 가능)
>
> **권장 패턴**
> ```java
> pool.shutdown();
> if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
>     pool.shutdownNow();
> }
> ```

---

## 섹션 5: GC & JIT 성능

### Q13. G1 GC와 Parallel GC의 주요 차이점은?

> [!answer]- 정답 보기
> | 구분 | G1 GC | Parallel GC |
> |------|-------|------------|
> | 기본 설정 | Java 9+ | Java 8 이전 |
> | 힙 구조 | Region 기반 (비연속) | 연속 세대 |
> | 일시 중단 목표 | 설정 가능 (`MaxGCPauseMillis`) | 없음 |
> | Old 수집 방식 | 동시 마킹 + 혼합 수집 | Full STW |
> | 최적화 목표 | 짧은 일시 중단 | 최대 처리량 |
>
> G1 선택: 응답 시간 민감 애플리케이션
> Parallel 선택: 배치 처리, 최대 처리량 필요

### Q14. JIT Warm-up이 성능 테스트에 미치는 영향은?

> [!answer]- 정답 보기
> JIT 컴파일은 **누적 호출 수** 기반으로 작동:
> - C1: 1,500회 호출 후 컴파일
> - C2: 10,000회 호출 후 컴파일
>
> **Warm-up 없이 측정 시 문제**:
> - 인터프리터 모드의 느린 실행 시간이 포함됨
> - 결과가 실제 운영 성능과 크게 다름
>
> **올바른 측정**:
> 1. 먼저 warm-up 루프 실행 (10,000회+)
> 2. 이후에 실제 측정 시작
> 3. JMH(Java Microbenchmark Harness) 사용 권장

### Q15. 다음 GC 설정의 안티패턴을 설명하세요: `-Xms4g -Xmx4g`

> [!answer]- 정답 보기
> `-Xms = -Xmx` → 힙 크기를 고정 (동적 조정 불가)
>
> **문제점**:
> - G1 GC의 동적 크기 조정 알고리즘이 제대로 작동 못 함
> - 실제 필요보다 많은 메모리 항상 점유
> - JVM이 부하에 따라 최적 힙 크기를 조정할 기회 없음
>
> **권장**: `-Xmx4g`만 설정, `-Xms`는 생략
> → JVM이 필요에 따라 힙 크기 자동 조정

---

## 분석 문제

### Q16. 다음 시나리오에서 어떤 동시성 도구가 적합한가?

시나리오:
a) 여러 HTTP 요청을 병렬로 처리하고 모든 결과를 기다려야 함
b) 서버 시작 시 캐시 로드, DB 연결, MQ 연결이 모두 완료된 후 요청 처리 시작
c) 여러 스레드가 카운터를 공유하며 증감

> [!answer]- 정답 보기
> a) **CompletableFuture** + `allOf()` 또는 **ExecutorService** + `invokeAll()`
> ```java
> List<Future<Result>> futures = executor.invokeAll(tasks);
> List<Result> results = futures.stream().map(Future::get).collect(toList());
> ```
>
> b) **CountDownLatch**
> ```java
> CountDownLatch latch = new CountDownLatch(3);
> // 각 초기화 완료 시: latch.countDown()
> latch.await(); // 메인 스레드 대기
> ```
>
> c) **AtomicInteger** (간단) 또는 **LongAdder** (고경합 시)
> ```java
> AtomicInteger counter = new AtomicInteger(0);
> counter.incrementAndGet();
> ```

---

## 패턴 요약

> [!summary]- 도구 선택 가이드
> ```
> 동기화 필요?
>     단순 read/write → volatile
>     복합 연산 → synchronized 또는 Atomic 클래스
>     다중 조건 → ReentrantLock + Condition
>
> 데이터 구조?
>     Map 공유 → ConcurrentHashMap
>     작업 큐 → BlockingQueue
>
> 비동기 작업?
>     단순 → Future + ExecutorService
>     체이닝 → CompletableFuture
>     주기적 → ScheduledExecutorService
>
> 동기화 포인트?
>     N개 완료 대기 → CountDownLatch
>     반복 배리어 → CyclicBarrier
> ```
