# TODO - 추가 학습 주제

> 현재 추가된 카드의 소스(CS 기술 면접 책)에는 없지만, Google/Naver 테크 기업 면접에서 질문될 수 있는 주제 모음.
> 각 주제별 소스를 확보하면 별도 카드로 추가 예정.

---

## 운영체제 심화

- [ ] **GC 알고리즘 (Garbage Collection)**: G1GC, ZGC, CMS, Shenandoah의 차이와 Stop-the-World 최소화 전략
- [ ] **epoll vs select/poll**: Linux epoll의 이벤트 기반 I/O 다중화, io_uring 구조
- [ ] **메모리 모델 (Java/C++ Memory Model)**: happens-before, volatile, memory barrier, CAS(Compare-And-Swap)
- [ ] **Lock-Free 자료구조**: CAS 기반 ABA 문제, Lock-Free Queue 구현
- [ ] **huge pages / THP(Transparent Huge Pages)**: 대용량 메모리 할당 최적화, JVM 활용
- [ ] **eBPF**: 커널 공간 프로그래밍, 네트워크 모니터링·필터링
- [ ] **커널 bypass (DPDK, RDMA)**: 고성능 네트워크 패킷 처리

---

## 컴퓨터 구조 심화

- [ ] **JIT 컴파일러**: 인터프리팅 vs JIT(Just-In-Time) vs AOT(Ahead-Of-Time) 비교, JVM HotSpot
- [ ] **WASM (WebAssembly)**: JVM과의 비교, 브라우저 외 서버사이드 WASM
- [ ] **캐시 일관성 프로토콜 (MESI)**: 멀티코어 캐시 일관성 유지 메커니즘
- [ ] **CPU 분기 예측 (Branch Prediction)**: 파이프라인 flush 비용, Spectre 취약점과의 관계
- [ ] **메모리 엔디안 실전 문제**: 네트워크 빅엔디안 ↔ x86 리틀엔디안 변환 (htonl, ntohl)

---

## 네트워크 심화

- [ ] **gRPC vs REST API**: HTTP/2 기반 gRPC, Protocol Buffers 직렬화, Stub 코드 생성
- [ ] **WebSocket vs SSE vs Long Polling**: 실시간 통신 방식 비교, 각각의 적합한 사용 사례
- [ ] **QUIC 내부 동작**: 0-RTT 핸드셰이크, 스트림 다중화, 연결 마이그레이션
- [ ] **TCP 혼잡 제어 심화**: CUBIC vs BBR 비교, Google의 BBR 선택 이유
- [ ] **DNS 레코드 종류**: A, AAAA, CNAME, MX, TXT, SRV 레코드 용도
- [ ] **CDN 동작 원리**: Edge Cache, Origin Pull, Cache Invalidation 전략
- [ ] **OAuth 2.0 / OpenID Connect**: Authorization Code Flow, PKCE, Refresh Token 관리
- [ ] **네트워크 보안**: CSRF, XSS, SQL Injection, CORS 정책, Content Security Policy

---

## 데이터베이스 심화

- [ ] **PostgreSQL WAL + MVCC 구현**: Tuple visibility 규칙, vacuum 프로세스
- [ ] **LSM-Tree vs B-Tree**: RocksDB, Cassandra의 LSM-Tree, 쓰기 증폭 문제
- [ ] **분산 락**: Redis SETNX/Redlock 알고리즘, ZooKeeper 기반 락
- [ ] **2PC (Two-Phase Commit) vs Saga**: 분산 트랜잭션 패턴, 보상 트랜잭션
- [ ] **Raft vs Paxos**: 리더 선출, 로그 복제, 멤버십 변경 처리
- [ ] **읽기 전용 레플리카 (Read Replica)**: Replication Lag, 읽기/쓰기 분리 전략
- [ ] **쿼리 실행 계획 (EXPLAIN)**: Cost-Based Optimizer, Index Hint, 쿼리 튜닝

---

## 자료구조/알고리즘 심화

- [ ] **Consistent Hashing 구현 상세**: 가상 노드(Virtual Node), 핫스팟 방지, 실무 라이브러리
- [ ] **Skip List**: 확률적 레벨 구조, Redis Sorted Set 내부 구현
- [ ] **Fenwick Tree (Binary Indexed Tree)**: 구간 합 O(log n) 업데이트, Segment Tree 대안
- [ ] **Topological Sort**: DAG의 위상 정렬, Kahn 알고리즘 vs DFS 기반
- [ ] **Bellman-Ford / Floyd-Warshall**: 음수 간선 처리, 모든 쌍 최단 경로
- [ ] **A* 알고리즘**: 휴리스틱 기반 경로 탐색, 게임 AI 응용

---

## 분산 시스템 / 시스템 디자인

- [ ] **메시지 큐 심화**: Kafka 파티션 리밸런싱, Consumer Group, 정확히 한 번 처리(EOS)
- [ ] **마이크로서비스 패턴**: Circuit Breaker, Bulkhead, Service Discovery, API Gateway
- [ ] **분산 캐시 전략**: Cache-Aside, Write-Through, Write-Behind, Cache Stampede 방지
- [ ] **분산 추적 (Distributed Tracing)**: OpenTelemetry, Span, Trace ID 전파
- [ ] **Rate Limiting 알고리즘**: Token Bucket, Sliding Window Counter, Leaky Bucket

---

*추가일: 2026-03-02*
