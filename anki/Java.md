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

