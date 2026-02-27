---
tags:
  - design-pattern
  - architecture
---
TARGET DECK: DesignPatterns.Core

Template Method는 {1:상위 클래스가 알고리즘 골격}을 정의하고 {2:하위 클래스가 세부 단계를 오버라이드}하는 패턴이며, [[Spring/Spring IoC-DI]]의 `BeanPostProcessor` 확장이 대표 사례다.
<!--ID: 1772211012721-->


Strategy 패턴은 {1:행위를 런타임에 교체 가능한 객체로 분리}해, [[Spring/Spring Cache]]의 CacheManager처럼 {2:LRU/LFU 정책을 주입}할 때 사용된다.
<!--ID: 1772211012722-->


Observer 패턴은 {1:주체가 상태 변화를 이벤트로 브로드캐스트}하고 {2:옵저버가 이를 구독}해 반응하도록 하여, [[MSA(MicroServices Architecture)]]의 Saga 코레오그래피 이벤트 설계에 직접 대응한다.
<!--ID: 1772211012723-->


Adapter 패턴은 {1:호출자 인터페이스와 구현체 인터페이스가 다를 때} 중간 계층을 둬 양쪽을 연결하며, REST 클라이언트가 gRPC 서비스를 호출할 때 {2:API Gateway에서 자주 사용}된다.
<!--ID: 1772211012724-->


Builder 패턴은 {1:복잡한 객체 생성 과정을 단계별로 분리}해 필수 필드를 강제하고, Protocol Buffers의 {2:`Message.Builder`}가 전형적인 구현이다.
<!--ID: 1772211012725-->


Sidecar 패턴은 {1:주 서비스와 같은 배포 단위}에 보조 컨테이너를 붙여 로깅·프록시·보안을 위탁하며, Service Mesh의 Envoy 프록시가 이 메커니즘을 따른다.
<!--ID: 1772211012726-->

