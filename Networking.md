---
tags:
  - network
  - reliability
---
TARGET DECK: Networking.Core

OSI 모델 전송 계층(L4)은 {1:종단 간 신뢰성}과 {2:흐름/혼잡 제어}를 담당해 애플리케이션 계층 설계가 하위 네트워크 세부 구현과 분리된다.
<!--ID: 1772211012741-->


TCP 3-way 핸드셰이크에서 클라이언트 상태는 {1:SYN-SENT→ESTABLISHED}, 서버 상태는 {2:SYN-RECEIVED→ESTABLISHED}로 변하며 이 과정이 끝나야 데이터 교환이 가능하다.
<!--ID: 1772211012742-->


BBR 혼잡 제어는 혼잡 신호로 {1:대역폭과 RTT}를 추정해 패킷 손실을 지표로 쓰는 Reno 대비 {2:버퍼블로트 내성}을 크게 높인다.
<!--ID: 1772211012743-->


TLS 1.3는 {1:1-RTT} 핸드셰이크에서 {2:Ephemeral Diffie-Hellman} 키를 교환해 API Gateway의 초기 지연을 줄인다.
<!--ID: 1772211012744-->


HTTP/2는 {1:스트림 다중화}와 {2:HPACK 헤더 압축}으로 동일 커넥션에서 수백 개 gRPC 호출을 병렬 처리한다.
<!--ID: 1772211012745-->


Service Mesh 데이터 평면은 {1:mTLS}를 기본 적용하고 제어 평면이 {2:인증서 롤링}을 자동화해 [[MSA(MicroServices Architecture)]]의 제로 트러스트 요구를 충족한다.
<!--ID: 1772211012746-->

