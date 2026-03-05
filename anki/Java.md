---
tags:
  - java
  - runtime
---
TARGET DECK: Java.Core

HotSpot JVM 힙은 {1:Young(Eden+Survivor)}과 {2:Old(Tenured)} 세대 구조로 나뉘어 객체 생존 기간에 따라 다른 수집기를 적용한다.
<!--ID: 1772211012715-->


G1 GC는 힙을 {1:균등한 Region}으로 나누고 {2:SATB(write barrier)}로 라이브셋을 추적해 목표 일시중지 시간을 튜닝한다.
<!--ID: 1772211012716-->


ForkJoinPool은 {1:Work-Stealing Deque}를 사용해 코어별 태스크를 분배하며 Java 병렬 스트림과 `CompletableFuture`의 기본 실행기다.
<!--ID: 1772211012717-->


Java Memory Model에서 `volatile` 쓰기는 {1:happens-before 관계}를 형성해 이후 읽기가 {2:업데이트된 값을 관측}하도록 강제한다.
<!--ID: 1772211012718-->


JPMS 모듈 선언서는 `module-info.java`에서 {1:requires/exports 절}을 정의해 런타임에 {2:불필요한 패키지 접근을 차단}한다.
<!--ID: 1772211012719-->


ZGC·Shenandoah 같은 최신 수집기는 {1:Load Barrier}를 활용해 수십 GB 힙에서도 {2:10ms 미만}의 일시중지 시간을 달성한다.
<!--ID: 1772211012720-->


Java {1:record}는 모든 필드가 final인 불변 클래스로 생성자·getter·equals·hashCode·toString을 {2:자동 생성}하고 {3:상속이 불가}해 DTO 타입에 적합하다.
<!--ID: 1772634131369-->


{1:sealed interface/class}는 허용된 하위 타입을 {2:permits}로 명시 제한해 닫힌 타입 계층을 모델링하며, 컴파일러가 {3:switch 패턴 매칭의 완전성(exhaustiveness)}을 검증할 수 있다.
<!--ID: 1772634131370-->


`{1:var}`는 지역 변수 타입을 {2:우변 초기화식에서 추론}하며, `var map = new HashMap<>();`처럼 쓰면 타입이 {3:`HashMap<Object, Object>`}로 추론되어 의도치 않은 타입이 될 수 있다.
<!--ID: 1772634131371-->


Java 14+ switch 표현식에서 `{1:yield}`는 블록 케이스에서 값을 반환하고, {2:화살표 케이스(->)}는 fall-through 없이 {3:한 케이스에 하나의 결과}를 매핑해 fall-through 버그를 방지한다.
<!--ID: 1772634131372-->


`{1:ClassNotFoundException}`은 런타임 문자열 클래스 로딩 시 클래스가 {2:없을 때} Checked Exception으로 발생하고, `{3:NoClassDefFoundError}`는 컴파일 시 존재하던 클래스가 런타임 클래스패스에 {4:없을 때} JVM Error로 처리한다.
<!--ID: 1772634131373-->


JVM 바이트코드 `{1:invokedynamic}`은 람다·메서드 참조·{2:record의 equals/hashCode}·문자열 연결(`+`) 최적화에서 {3:부트스트랩 메서드}를 통해 런타임에 호출 대상을 동적으로 결정한다.
<!--ID: 1772634131374-->


Java에서 `{1:count++}`는 읽기→증가→쓰기 3단계라 멀티스레드 환경에서 {2:경쟁 조건(Race Condition)}이 발생한다. `{3:AtomicInteger.incrementAndGet()}`은 CAS(Compare-And-Swap)로 원자적으로 증가한다.
<!--ID: 1772634131375-->


`{1:volatile}`은 CPU 캐시를 우회해 {2:메인 메모리 가시성}을 보장하지만 원자성은 없고, `{3:synchronized}`는 원자성·가시성을 모두 보장하지만 {4:모니터 락 획득·해제} 비용이 크다.
<!--ID: 1772634131376-->


`{1:BlockingQueue.put()}`은 큐가 가득 차면 {2:블로킹}하고 `take()`는 비어 있으면 블로킹하며, `{3:offer()}`/`poll()`은 논블로킹으로 {4:실패 시 false/null 반환}해 타임아웃과 함께 사용한다.
<!--ID: 1772634131377-->


`{1:ExecutorService.shutdown()}`은 진행 중인 태스크를 완료 후 종료하고, `{2:shutdownNow()}`는 대기 태스크를 취소하고 실행 중인 스레드에 {3:interrupt() 신호}를 보낸다.
<!--ID: 1772634131378-->


{1:G1 GC}는 힙을 동일 크기 {2:Region}으로 나눠 점진적으로 수집해 STW를 줄이며 `-XX:MaxGCPauseMillis`로 목표 시간을 설정할 수 있고, {3:Parallel GC}는 전체 힙을 한 번에 수집해 {4:처리량(Throughput) 최대화}에 초점을 둔다.
<!--ID: 1772634131379-->


`{1:-Xms}`(초기 힙)와 `{2:-Xmx}`(최대 힙)를 다르게 설정하면 힙 확장 시 {3:Full GC와 메모리 재할당}이 발생해 서비스 지연이 생길 수 있으므로, 프로덕션에서는 {4:두 값을 동일하게} 설정하는 것이 권장된다.
<!--ID: 1772634131380-->


교착 상태 4조건은 {1:상호 배제 + 점유 대기 + 비선점 + 순환 대기}이며, Java에서 {2:Lock Ordering(자원 획득 순서 고정)}이나 `{3:tryLock(타임아웃 후 반환)}`으로 예방한다.
<!--ID: 1772634131381-->


synchronized {1:블록}은 바이트코드에 {2:monitorenter/monitorexit}가 명시되고, synchronized {3:메서드}는 메서드 플래그에 {4:ACC_SYNCHRONIZED}를 설정해 JVM이 자동으로 모니터를 관리한다.
<!--ID: 1772674610025-->


JIT {1:C1 컴파일러}는 {2:1,500회} 호출 후 적용하고, {3:C2}는 {4:10,000회} 후 깊은 최적화를 수행한다. 성능 측정 전 충분한 {5:Warm-up}이 없으면 인터프리터 모드 비용이 섞여 실제 운영 성능과 달라진다.
<!--ID: 1772674610026-->


여러 비동기 요청 결과를 모두 기다릴 때는 {1:CompletableFuture.allOf()}, N개 초기화 완료 대기에는 {2:CountDownLatch}, 고경합 카운터에는 {3:LongAdder}가 AtomicInteger보다 효율적이다.
<!--ID: 1772674610027-->


G1 GC는 {1:동적 힙 크기 조정 알고리즘}을 내장해 `-Xms4g -Xmx4g`처럼 {2:힙을 고정하면} 이 기능이 무력화된다. G1 GC에서는 {3:-Xmx만 설정}해 부하에 따른 자동 조정을 허용하는 것도 고려할 수 있다.
<!--ID: 1772674610028-->


