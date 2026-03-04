---
tags:
  - java
  - concurrency
  - jmm
  - java-memory-model
  - synchronized
  - volatile
  - deadlock
  - thread-safety
source_pdf: 기본기가 탄탄한 자바 개발자.pdf
part: Chapter 5
keywords: synchronized, volatile, JMM, happens-before, synchronizes-with, deadlock, thread-states
---

# 동시성 기초 & Java Memory Model

## 관련 노트
- [[03-클래스로딩과바이트코드]] — synchronized 바이트코드
- [[05-동시성라이브러리]] — java.util.concurrent
- [[Practice-Java]] — 연습 문제

---

## 1. Thread 상태 다이어그램

```
new Thread()
    │
    ▼
  NEW
    │  thread.start()
    ▼
RUNNABLE ◄──────────────────────────────────────┐
    │                                            │
    ├──► BLOCKED    (synchronized lock 대기)     │
    │         │  lock 획득                       │
    │         └──────────────────────────────────┤
    │                                            │
    ├──► WAITING    (Object.wait() 호출)         │
    │         │  notify()/interrupt()            │
    │         └──────────────────────────────────┤
    │                                            │
    ├──► TIMED_WAITING (Thread.sleep(t) 등)      │
    │         │  시간 경과/interrupt()            │
    │         └──────────────────────────────────┘
    │  run() 완료
    ▼
TERMINATED
```

> [!important] BLOCKED vs WAITING
> - BLOCKED: `synchronized` 블록 진입 대기 (lock 경쟁)
> - WAITING: `Object.wait()` 호출, 다른 스레드의 `notify()` 대기

---

## 2. synchronized

```java
class BankAccount {
    private double balance;
    private final Object lock = new Object();

    // synchronized 메서드 — this 객체가 lock
    public synchronized void deposit(double amount) {
        balance += amount;
    }

    // synchronized 블록 — 명시적 lock 객체
    public void withdraw(double amount) {
        synchronized (lock) {
            if (balance >= amount) {
                balance -= amount;
            }
        }
    }
}
```

### synchronized 특성

| 특성 | 설명 |
|------|------|
| 재진입성 | 같은 스레드가 같은 lock을 중첩 획득 가능 |
| 대상 | 인스턴스 (`this`) 또는 Class 객체 |
| 바이트코드 | 블록 → `monitorenter/monitorexit`, 메서드 → `ACC_SYNCHRONIZED` |

### 완전히 동기화된 객체 (Fully Synchronized Object) 규칙

1. 모든 필드는 생성자에서 초기화
2. public 필드 없음
3. **모든 메서드** synchronized
4. 모든 메서드는 유한한 시간 내에 종료

---

## 3. volatile

```java
class Task implements Runnable {
    private volatile boolean shutdown = false;  // volatile!

    public void run() {
        while (!shutdown) {
            doWork();
        }
    }

    public void stop() {
        shutdown = true;  // 다른 스레드에서 즉시 보임
    }
}
```

| 특성 | 설명 |
|------|------|
| 가시성 | write → 즉시 메인 메모리에 flush; read → 항상 메인 메모리에서 읽음 |
| 원자성 | long/double 쓰기는 원자적 보장; **복합 연산(i++)은 보장 안 됨** |
| 순서 | volatile write Synchronizes-With 이후 volatile read |

> [!warning] volatile 함정
> `volatile int count; count++;` — 원자적이지 않음!
> `count++` = `read` + `increment` + `write` (세 단계)
> → `AtomicInteger` 사용해야 함

---

## 4. Java Memory Model (JMM)

JMM은 멀티스레드 프로그램에서 메모리 연산의 가시성과 순서를 정의함.

### Synchronizes-With 관계 (핵심 규칙)

| 규칙 | 설명 |
|------|------|
| monitor unlock **S-W** subsequent lock | 잠금 해제 후 재획득 시 이전 변경사항 보임 |
| volatile write **S-W** subsequent volatile read | volatile 쓰기 후 읽기 시 변경사항 보임 |
| `Thread.start()` **S-W** first action of new thread | 스레드 시작 전 작업이 새 스레드에 보임 |
| `Thread.join()` **S-W** last action of joined thread | join 반환 후 합류된 스레드의 작업 보임 |

### Happens-Before 전이성

```
A Happens-Before B
B Happens-Before C
──────────────────
A Happens-Before C   (전이성)
```

> [!important] "어느 스레드가 먼저냐"가 아님
> JMM은 **가시성(visibility)** 을 정의함:
> "A가 B보다 happens-before이면 A의 결과가 B에서 보임이 보장됨"

---

## 5. Lost Update (손실 갱신) 안티패턴

```java
// ❌ 위험한 코드
class Account {
    private double balance = 100.0;

    public double getBalance() { return balance; }  // synchronized 없음

    public synchronized void setBalance(double b) { balance = b; }
}

// 스레드 T1, T2 동시 실행:
// T1: double b1 = acc.getBalance();  // 100
// T2: double b2 = acc.getBalance();  // 100
// T1: acc.setBalance(b1 - 10);       // 90
// T2: acc.setBalance(b2 - 20);       // 80  ← T1의 차감이 사라짐!
```

> [!warning] 해결책
> read-modify-write 전체를 하나의 synchronized 블록으로 감싸야 함

---

## 6. Deadlock (교착상태)

```java
// ❌ 교착상태 발생 가능
void transfer(Account other, double amount) {
    synchronized (this) {
        synchronized (other) {  // 순서가 일관되지 않으면 deadlock!
            this.balance -= amount;
            other.balance += amount;
        }
    }
}

// ✅ 해결책: 일관된 잠금 순서 (accountId로 정렬)
void transfer(Account other, double amount) {
    Account first  = this.id < other.id ? this : other;
    Account second = first == this ? other : this;
    synchronized (first) {
        synchronized (second) {
            this.balance -= amount;
            other.balance += amount;
        }
    }
}
```

### Deadlock 발생 조건 (Coffman 4가지 조건)

1. **상호 배제** — 자원을 하나의 스레드만 사용
2. **점유 대기** — 자원을 보유한 채로 다른 자원 대기
3. **비선점** — 강제로 자원 빼앗을 수 없음
4. **순환 대기** — A→B, B→A 형태의 순환 의존

> [!tip] 해결법
> - **일관된 잠금 순서** (가장 실용적)
> - Lock timeout (`ReentrantLock.tryLock(timeout)`)
> - 잠금 계층 구조 설계

---

## 7. 불변성 (Immutability)

```java
// ✅ 불변 클래스 패턴
public final class ImmutablePoint {
    private final int x;
    private final int y;

    public ImmutablePoint(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int getX() { return x; }
    public int getY() { return y; }
    // setter 없음
}
```

> [!important] `final` 참조 ≠ 불변 객체
> ```java
> private final List<String> items = new ArrayList<>();
> items.add("hello");  // 가능! — 참조만 final, 객체는 mutable
> ```
> 진짜 불변: 모든 필드 final + 모든 필드가 불변 타입

> [!tip] Builder 패턴
> 가변 Builder로 누적 → 불변 객체로 반환
> ```java
> FXOrder order = FXOrder.builder()
>     .units(100).pair(EURUSD).side(BUY)
>     .build();  // 불변 FXOrder 반환
> ```
