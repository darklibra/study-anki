---
tags:
  - web
  - frontend-platform
---
TARGET DECK: Web.Core

브라우저 렌더링 파이프라인은 {1:HTML 파싱→DOM}, {2:CSS 파싱→CSSOM}을 거쳐 Render Tree를 만든 뒤 Layout/Paint를 수행한다.
<!--ID: 1772211012703-->


Cache-Control 헤더의 {1:max-age}는 브라우저 캐시 만료를 정의하고 {2:s-maxage}는 CDN 같은 공유 캐시 TTL을 별도로 설정한다.
<!--ID: 1772211012704-->


Content-Security-Policy는 {1:허용된 리소스 출처 목록}을 선언해 XSS를 구조적으로 차단한다.
<!--ID: 1772211012705-->


SPA는 {1:초기 렌더링이 JS 실행 이후}라 첫 페인트까지 지연되지만, SSR은 {2:서버에서 완성된 HTML을 전송}해 초기 응답을 단축한다.
<!--ID: 1772211012706-->


CDN 엣지 노드는 {1:사용자 지리적으로 가까운 캐시 PoP}로 구성돼 백본 왕복 시간을 줄인다.
<!--ID: 1772211012707-->


WebSocket 업그레이드는 {1:HTTP/1.1 101 Switching Protocols 응답}으로 확정되며 인증 헤더는 [[WebSocket]] 문서처럼 핸드셰이크 인터셉터에서 검증한다.
<!--ID: 1772211012708-->

