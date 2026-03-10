---
tags:
---
TARGET DECK: Realtime Communication / Streaming

**MSA에서 API Gateway, WebSocket을 사용할때 인증 문제 해결 방법**
- {1:API Gateway에서 토큰 검증}
- {1:Custom Handshake Interceptor로 사용자 정보 추출}
- {1:WebSocket Session에 Principal 주입}
- {1:ConfigureClientInboundChannel을 통한 인증 정보 전달}
<!--ID: 1772211012761-->



WebSocket에서 CustomHandshakeInterceptor는 Handshake 단계에서 Query Parameter 또는 Header에서 {1:JWT 토큰}을 추출, {1:토큰을 검증}하여 {1:사용자 정보를 추출} 한 후 {1:WebSocket Session Attributes}에 저장합니다. 이 정보는 이후 {1:ChannelInterceptor}에서 Principal 생성에 사용.
<!--ID: 1772211012762-->



**AuthChannelInterceptor에서 Principal 주입 과정**
1. {1:STOMP CONNECT} 메시지 감지
2. {1:WebSocket Session Attributes}에서 userId 가져오기
3. {1:Custom Principal 객체 생성(WebSocketPrincipal)}
4. STOMP Header에 {1:Principal 설정(`accessor.setUser(princiapal)`)}
<!--ID: 1772211012763-->


