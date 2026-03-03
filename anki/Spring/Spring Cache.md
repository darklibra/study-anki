---
tags:
  - spring
---

TARGET DECK: Spring

Spring Cache 주요 어느테이션(Core Annotations)
- @Cacheable: 메서드 결과를 캐시에 저장하고, 동일한 인자로 호출 시 캐시된 값을 반환합니다.
- @CachePut: 메서드를 항상 실행하고 결과로 캐시를 갱신
- @CacheEvict: 캐시에서 데이터를 제거하며, 주로 데이터 변경 시 일관성 유지에 사용
- @CacheConfig: 클래스 레벨에서 공통 캐시 설정을 적용, 모든 메서드에 공통 캐시 이름을 지정
- @Caching: 하나의 메서드에 여러 캐시 작업을 결합