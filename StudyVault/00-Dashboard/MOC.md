---
type: dashboard
title: CS 기술 면접 StudyVault
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
---

# CS 기술 면접 StudyVault — MOC

#cs #moc #dashboard

> [!info] 학습 가이드
> 이 StudyVault는 **이것이 취업을 위한 컴퓨터 과학이다** 교재를 기반으로 작성되었습니다.
> 각 개념 노트 → 연습 문제 순서로 학습하세요.
> ★★★ = 최고 빈도 출제, ★★ = 자주 출제, ★ = 가끔 출제

---

## 📚 Topic Map

### 01 — 컴퓨터 구조 (CH02)

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../01-컴퓨터구조/01-컴퓨터구조-개요\|컴퓨터구조 개요]] ★★ | 폰 노이만, 하드웨어 구성, 데이터 단위 |
| [[../01-컴퓨터구조/02-컴퓨터가-이해하는-정보\|컴퓨터가 이해하는 정보]] ★★ | 이진수, 2의 보수, 인코딩, ISA |
| [[../01-컴퓨터구조/03-CPU\|CPU]] ★★★ | ALU·CU·레지스터, 인터럽트, 파이프라인, CISC/RISC |
| [[../01-컴퓨터구조/04-메모리와-캐시\|메모리와 캐시]] ★★★ | DRAM·SRAM, 캐시 지역성, 쓰기 정책 |
| [[../01-컴퓨터구조/05-보조기억장치와-입출력\|보조기억장치와 입출력]] ★★ | RAID, DMA, PCIe |
| [[../01-컴퓨터구조/Practice-컴퓨터구조\|Practice 컴퓨터구조]] | 15문제 |

### 02 — 운영 체제 (CH03)

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../02-운영체제/01-운영체제-개요\|운영체제 개요]] ★★ | 커널, 시스템 콜, 듀얼 모드 |
| [[../02-운영체제/02-프로세스와-스레드\|프로세스와 스레드]] ★★★ | PCB, 상태, 컨텍스트 스위치, IPC |
| [[../02-운영체제/03-동기화와-교착상태\|동기화와 교착상태]] ★★★ | 뮤텍스·세마포어, 교착상태 4조건 |
| [[../02-운영체제/04-CPU-스케줄링\|CPU 스케줄링]] ★★★ | FCFS·SJF·RR, CFS, 에이징 |
| [[../02-운영체제/05-가상메모리\|가상 메모리]] ★★★ | 페이징, TLB, 페이지 교체 |
| [[../02-운영체제/06-파일시스템\|파일시스템]] ★★ | inode, FAT, 저널링 |
| [[../02-운영체제/Practice-운영체제\|Practice 운영체제]] | 15문제 |

### 03 — 자료 구조 (CH04)

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../03-자료구조/01-자료구조-개요\|자료구조 개요]] ★★ | Big-O, 복잡도 비교 |
| [[../03-자료구조/02-배열과-연결리스트\|배열과 연결리스트]] ★★★ | O(1) 접근, 동적 배열, 연결리스트 |
| [[../03-자료구조/03-스택과-큐\|스택과 큐]] ★★★ | LIFO·FIFO, 활용 사례 |
| [[../03-자료구조/04-해시테이블\|해시테이블]] ★★★ | 해시 충돌, 체이닝·개방주소법 |
| [[../03-자료구조/05-트리\|트리]] ★★★ | BST·AVL·RB트리, 힙, B+트리, 트라이 |
| [[../03-자료구조/06-그래프\|그래프]] ★★★ | DFS·BFS, 다익스트라·벨만-포드, MST |
| [[../03-자료구조/Practice-자료구조\|Practice 자료구조]] | 15문제 |

### 04 — 네트워크 (CH05)

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../04-네트워크/01-네트워크-개요\|네트워크 개요]] ★★★ | OSI·TCP/IP, 캡슐화, 포트 |
| [[../04-네트워크/02-물리-데이터링크계층\|물리·데이터링크 계층]] ★★ | 이더넷, MAC, CSMA/CD, 스위치 |
| [[../04-네트워크/03-네트워크계층-IP\|네트워크 계층 — IP]] ★★★ | IPv4·IPv6, DHCP, ICMP, ARP, NAT |
| [[../04-네트워크/04-전송계층-TCP-UDP\|전송 계층 — TCP/UDP]] ★★★ | 3-way·4-way handshake, 흐름·혼잡 제어 |
| [[../04-네트워크/05-응용계층-HTTP기초\|응용 계층 — HTTP 기초]] ★★★ | DNS, URI, HTTP 메서드, 상태코드 |
| [[../04-네트워크/06-응용계층-HTTP응용\|응용 계층 — HTTP 응용]] ★★★ | 쿠키·세션·JWT, 캐시, HTTPS/TLS, CORS |
| [[../04-네트워크/07-프록시와-로드밸런싱\|프록시와 로드밸런싱]] ★★ | 포워드·리버스 프록시, CDN, WebSocket |
| [[../04-네트워크/Practice-네트워크\|Practice 네트워크]] | 15문제 |

### 05 — 데이터베이스 (CH06)

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../05-데이터베이스/01-데이터베이스-개요\|데이터베이스 개요]] ★★★ | ACID, 트랜잭션, 격리 수준, 락 |
| [[../05-데이터베이스/02-RDBMS기본\|RDBMS 기본]] ★★★ | PK·FK, 조인, 무결성, 집계 |
| [[../05-데이터베이스/03-SQL\|SQL]] ★★★ | SELECT, JOIN, 서브쿼리, 윈도우 함수 |
| [[../05-데이터베이스/04-효율적쿼리\|효율적 쿼리]] ★★★ | 인덱스, B+트리, EXPLAIN, N+1 |
| [[../05-데이터베이스/05-DB설계-정규화\|DB 설계·정규화]] ★★ | 1·2·3NF, BCNF, 역정규화 |
| [[../05-데이터베이스/06-NoSQL\|NoSQL]] ★★ | CAP, BASE, Redis, MongoDB, Cassandra |
| [[../05-데이터베이스/Practice-데이터베이스\|Practice 데이터베이스]] | 15문제 |

### 06 — 시스템 설계

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../06-시스템설계/01-규모확장성-기초\|규모확장성 기초]] ★★★ | 수직·수평 확장, 로드밸런서, CDN, 캐시, 샤딩 |
| [[../06-시스템설계/02-처리율제한-알고리즘\|처리율 제한]] ★★★ | 토큰 버킷, 슬라이딩 윈도우, 분산 카운터 |
| [[../06-시스템설계/03-안정해시와-키값저장소\|안정 해시 & 키-값 저장소]] ★★★ | 일관 해시, 가상 노드, 복제, CAP |
| [[../06-시스템설계/04-고유ID-URL단축기\|고유 ID & URL 단축기]] ★★ | Snowflake, Base62, 리다이렉트 |
| [[../06-시스템설계/05-웹크롤러-알림시스템\|웹 크롤러 & 알림 시스템]] ★★ | Frontier, BFS, 중복 제거, 팬아웃 |
| [[../06-시스템설계/06-뉴스피드와-채팅\|뉴스피드 & 채팅]] ★★★ | 팬아웃 온쓰기/온읽기, WebSocket, Presence |
| [[../06-시스템설계/07-검색자동완성-미디어\|검색 자동완성 & 미디어]] ★★ | 트라이, CDN 비디오 스트리밍 |
| [[../06-시스템설계/08-위치기반-분산서비스\|위치 기반 & 분산 서비스]] ★★ | Geohash, Quadtree, 분산 메시지 큐 |
| [[../06-시스템설계/09-데이터파이프라인\|데이터 파이프라인]] ★★ | 광고 클릭 집계, 타임시리즈 DB, 스트리밍 |
| [[../06-시스템설계/10-결제와-금융시스템\|결제 & 금융 시스템]] ★★★ | 멱등성, 더블-엔트리, 외부 정산 |
| [[../06-시스템설계/11-이메일-객체저장소-순위표\|분산 이메일 & 객체저장소 & 순위표]] ★★ | SMTP/IMAP, S3, Redis Sorted Set, 고정/해시 파티션 |
| [[../06-시스템설계/Practice-시스템설계\|Practice 시스템설계]] | 25문제 |

### 07 — Java

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../07-Java/01-모던자바-언어기능\|모던 Java 언어 기능]] ★★★ | var, text block, switch, record, sealed, pattern matching |
| [[../07-Java/02-자바모듈시스템\|자바 모듈 시스템 (JPMS)]] ★★ | module-info, exports, requires, jlink |
| [[../07-Java/03-클래스로딩과바이트코드\|클래스 로딩 & 바이트코드]] ★★★ | 로딩 단계, ClassLoader, reflection, invokedynamic |
| [[../07-Java/04-동시성기초-JMM\|동시성 기초 & JMM]] ★★★ | synchronized, volatile, JMM, happens-before, deadlock |
| [[../07-Java/05-동시성라이브러리\|JDK 동시성 라이브러리]] ★★★ | Atomic, Lock, ConcurrentHashMap, BlockingQueue, Future |
| [[../07-Java/06-GC와성능최적화\|GC & JIT 성능 최적화]] ★★★ | G1 GC, Mark-Sweep, JIT, C1/C2, JFR |
| [[../07-Java/Practice-Java\|Practice Java]] | 16문제 |

### 08 — 소프트웨어 아키텍처

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../08-소프트웨어아키텍처/01-아키텍처-기초\|아키텍처 기초]] ★★★ | 구조·특성·결정·원칙, 아키텍트 8역할, 기술 너비/깊이 |
| [[../08-소프트웨어아키텍처/02-모듈성\|모듈성]] ★★★ | 응집, 커플링(Ca/Ce), 커네이선스(정적/동적), 강도/지역성/차수 |
| [[../08-소프트웨어아키텍처/03-아키텍처-특성\|아키텍처 특성]] ★★★ | 운영/구조/공통 특성, 피트니스 함수, 거버넌스 |
| [[../08-소프트웨어아키텍처/04-컴포넌트-설계\|컴포넌트 설계]] ★★ | 아키텍처 퀀텀, 엔티티 트랩, Actor/Action, Event Storming |
| [[../08-소프트웨어아키텍처/05-아키텍처-스타일-모놀리식\|모놀리식 아키텍처 스타일]] ★★★ | Big Ball of Mud, 8 Fallacies, 레이어드, 파이프라인, 마이크로커널 |
| [[../08-소프트웨어아키텍처/06-아키텍처-스타일-분산\|분산 아키텍처 스타일]] ★★★ | 서비스 기반, 이벤트 기반(브로커/미디에이터), 공간 기반, SOA, 마이크로서비스 |
| [[../08-소프트웨어아키텍처/07-아키텍처-결정과-거버넌스\|아키텍처 결정과 거버넌스]] ★★ | ADR, 리스크 매트릭스, 리스크 스토밍, 콘웨이 법칙 |
| [[../08-소프트웨어아키텍처/Practice-소프트웨어아키텍처\|Practice 소프트웨어아키텍처]] | 14문제 |

### 09 — 소프트웨어 아키텍처 The Hard Parts

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../09-아키텍처하드파트/01-퀀텀과커플링\|퀀텀과 커플링]] ★★★ | 피트니스 함수, 아키텍처 퀀텀, 정적/동적 커플링 |
| [[../09-아키텍처하드파트/02-서비스세분도-분해\|서비스 세분도와 분해]] ★★★ | 세분도 분해인 6가지, 통합인, 변동성 기반 분해 |
| [[../09-아키텍처하드파트/03-데이터오너십-분산트랜잭션\|데이터 오너십과 분산 트랜잭션]] ★★★ | 단독/공통/공동 오너십, ACID vs BASE, 최종 일관성 패턴 |
| [[../09-아키텍처하드파트/04-분산워크플로-사가\|분산 워크플로와 사가]] ★★★ | 오케스트레이션/코레오그래피, 사가 8패턴, 보상 트랜잭션 |
| [[../09-아키텍처하드파트/05-계약-분석데이터\|계약과 분석 데이터]] ★★ | 엄격/느슨한 계약, 스탬프 커플링, 데이터 메시, DPQ |
| [[../09-아키텍처하드파트/Practice-아키텍처하드파트\|Practice 아키텍처 하드파트]] | 15문제 |

### 10 — 아파치 카프카

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../10-카프카/01-카프카기초-아키텍처\|카프카 기초와 아키텍처]] ★★★ | 토픽·파티션·오프셋, 컨슈머그룹, ISR, HWM, ACK, 전달보증 |
| [[../10-카프카/02-카프카내부동작\|카프카 내부 동작]] ★★★ | 리더에포크, 컨트롤러, 로그세그먼트, 스티키파티셔닝, 정확히한번, 리밸런싱 |
| [[../10-카프카/03-카프카커넥트-스트림즈\|카프카 커넥트와 스트림즈]] ★★★ | Kafka Connect, Source/Sink Connector, 스키마 레지스트리, Avro, Kafka Streams |
| [[../10-카프카/04-카프카운영-보안\|카프카 운영과 보안]] ★★ | JMX/Prometheus/Grafana, 롤링업그레이드, SSL/SASL/ACL, KRaft |
| [[../10-카프카/Practice-카프카\|Practice 카프카]] | 15문제 |

### 11 — 애자일 아키텍처

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../11-애자일아키텍처/01-애자일아키텍처-기초\|애자일 아키텍처 기초]] ★★★ | Heart of Agile, PDCA, BUFD 안티패턴, 디츨러 법칙, 성숙도 모델, SAFe |
| [[../11-애자일아키텍처/02-애자일아키텍트-역할\|애자일 아키텍트 역할]] ★★★ | 정원사·엘리베이터·부주방장 메타포, 럼스필드 모델, 의도적 아키텍처, MVA |
| [[../11-애자일아키텍처/03-기술적기민함-DevOps\|기술적 기민함과 DevOps]] ★★★ | LRM, HBS, 교살자·부패방지 패턴, CI/CD, 피처 플래그, 블루 그린, 카나리 릴리스 |
| [[../11-애자일아키텍처/04-품질속성-린거버넌스\|품질 속성과 린 거버넌스]] ★★ | QAS, CAP 이론, ATAM, SARM, C4 모델, 골디락스 거버넌스, 가치 흐름 |
| [[../11-애자일아키텍처/Practice-애자일아키텍처\|Practice 애자일아키텍처]] | 15문제 |

### 12 — Spring 기초

> 출처: 스프링 인 액션 5판 + 전문가를 위한 스프링5

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../12-Spring기초/01-Spring-Web-MVC\|Spring Web MVC]] ★★★ | @Controller vs @RestController, DispatcherServlet, Thymeleaf, Validation |
| [[../12-Spring기초/02-Spring-Data-JPA\|Spring Data JPA]] ★★★ | JpaRepository, @Query, @Transactional, N+1, Auditing |
| [[../12-Spring기초/03-Spring-Config-Testing\|Spring 설정과 테스트]] ★★★ | PropertySource, @ConfigurationProperties, Profile, @SpringBootTest, MockMvc |
| [[../12-Spring기초/04-Spring-REST-Messaging\|REST & 메시징]] ★★ | RestTemplate vs WebClient, Mono/Flux, JMS·RabbitMQ·Kafka 비교 |
| [[../12-Spring기초/05-Spring-AOP\|Spring AOP]] ★★★ | @Around, Pointcut, JDK Proxy vs CGLIB, self-invocation 문제 |
| [[../12-Spring기초/Practice-Spring기초\|Practice Spring기초]] | 10문제 |

### 13 — Spring Cloud MSA

> 출처: 스프링으로 하는 마이크로서비스 구축

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../13-Spring클라우드-MSA/01-MSA-기초-SpringBoot\|MSA 기초와 Spring Boot]] ★★★ | 모놀리식 vs MSA, C4 모델, 동기/비동기 통신 |
| [[../13-Spring클라우드-MSA/02-서비스디스커버리-Eureka\|서비스 디스커버리 (Eureka)]] ★★★ | Eureka 아키텍처, @LoadBalanced, Self-Preservation |
| [[../13-Spring클라우드-MSA/03-게이트웨이-구성관리\|게이트웨이 & 구성 관리]] ★★★ | Route/Predicate/Filter, JWT GlobalFilter, Config Server, @RefreshScope |
| [[../13-Spring클라우드-MSA/04-탄력성-Resilience4j\|탄력성 (Resilience4j)]] ★★★ | Circuit Breaker, Retry, RateLimiter, TimeLimiter, Bulkhead |
| [[../13-Spring클라우드-MSA/05-분산추적-Docker-K8s\|분산 추적 & 컨테이너]] ★★ | Zipkin, EFK, Dockerfile, K8s YAML, Helm |
| [[../13-Spring클라우드-MSA/Practice-SpringMSA\|Practice SpringMSA]] | 11문제 |

### 14 — Spring Security

> 출처: 스프링 시큐리티 인 액션

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../14-Spring시큐리티/01-인증-아키텍처\|인증 아키텍처]] ★★★ | SecurityFilterChain, AuthenticationProvider, UserDetailsService, PasswordEncoder |
| [[../14-Spring시큐리티/02-권한부여-OAuth2\|권한부여 & OAuth2]] ★★★ | @PreAuthorize, @PostAuthorize, Authorization Code + PKCE, JWT |
| [[../14-Spring시큐리티/03-필터체인-고급\|필터체인 고급]] ★★★ | OncePerRequestFilter, CSRF, CORS, Session, Security Headers |
| [[../14-Spring시큐리티/Practice-Spring시큐리티\|Practice Spring시큐리티]] | 10문제 |

### 15 — Spring Batch

> 출처: 스프링배치 완벽가이드

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../15-Spring배치/01-배치-아키텍처\|배치 아키텍처]] ★★★ | Job, Step, JobInstance, JobExecution, ExecutionContext, JobRepository |
| [[../15-Spring배치/02-Chunk-기반-처리\|Chunk 기반 처리]] ★★★ | ItemReader, ItemProcessor, ItemWriter, Skip, Retry |
| [[../15-Spring배치/03-Job-Flow-확장\|Job Flow & 확장]] ★★★ | 조건부 실행, Multi-threaded Step, Partitioning, Remote Chunking |
| [[../15-Spring배치/Practice-Spring배치\|Practice Spring배치]] | 9문제 |

### 16 — 클린 아키텍처 (Part 2–6)

> 출처: 클린 아키텍처 (로버트 C. 마틴), 집중 범위: Part 2~6

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../16-클린아키텍처/01-프로그래밍-패러다임과-불변성\|프로그래밍 패러다임과 불변성]] ★★ | 구조적/객체 지향/함수형, 불변성, 이벤트 소싱 |
| [[../16-클린아키텍처/02-SOLID-설계-원칙\|SOLID 설계 원칙]] ★★★ | SRP, OCP, LSP, ISP, DIP, 액터 분리 |
| [[../16-클린아키텍처/03-컴포넌트-응집과-결합\|컴포넌트 응집과 결합]] ★★★ | REP·CCP·CRP, ADP·SDP·SAP, 배포 경계 |
| [[../16-클린아키텍처/04-클린-아키텍처-경계와-정책\|클린 아키텍처 경계와 정책]] ★★★ | 의존성 규칙, 경계, 험블 객체, 서비스화 전략 |
| [[../16-클린아키텍처/05-세부사항과-패키징-패턴\|세부사항과 패키징 패턴]] ★★ | DB/웹/프레임워크 = 세부사항, 패키징 비교 |
| [[../16-클린아키텍처/Practice-클린아키텍처\|Practice 클린 아키텍처]] | 10문제 (6R·2A·2An) |

### 17 — 분산 시스템 패턴 (Patterns of Distributed Systems)

> 출처: Patterns of Distributed Systems, 집중 범위: Part 1~6 (30개 패턴)
> [!info] 소스 검증: 차례 + 중간/후반부 샘플로 노트 범위를 다시 대조했다. [[../17-분산시스템패턴/00-소스-매핑\|소스 매핑과 범위 검증]]

| 파일 | 핵심 키워드 |
|------|-----------|
| [[../17-분산시스템패턴/00-소스-매핑\|소스 매핑과 범위 검증]] | Part 1~6 페이지 범위, Pattern 1~30 배치, 검증 근거 |
| [[../17-분산시스템패턴/01-분산시스템-약속과-위험\|분산 시스템의 약속과 위험]] ★★★ | 리소스 한계, 큐잉, 장애 모델, stateless/stateful 분리 |
| [[../17-분산시스템패턴/02-단일서버-견고성과-패턴사고\|단일 서버를 넘어서는 견고성 사고]] ★★★ | WAL 규율, 리더 실패, 세대 시계, 파티션+복제 |
| [[../17-분산시스템패턴/03-로그와-리더기초패턴\|로그와 리더 기초 패턴]] ★★★ | 쓰기 전 로그, 분할 로그, 로우 워터마크, 리더-팔로워 |
| [[../17-분산시스템패턴/04-정족수와-세대시계\|정족수·세대 시계·하이 워터마크]] ★★★ | 하트비트, 과반수, 세대 시계, 하이 워터마크 |
| [[../17-분산시스템패턴/05-합의와-복제로그\|합의·복제 로그·큐 패턴]] ★★★ | Paxos/Multi-Paxos, 단일 갱신 큐, 요청 대기 목록 |
| [[../17-분산시스템패턴/06-멱등과-버전일관성\|멱등 수신·팔로워 읽기·버전 일관성]] ★★★ | 멱등 수신자, 팔로워 읽기, MVCC, 버전 벡터 |
| [[../17-분산시스템패턴/07-파티션과-트랜잭션패턴\|파티션·범위·2단계 커밋]] ★★★ | 고정/범위 파티션, 2PC, 리밸런스 |
| [[../17-분산시스템패턴/08-분산시간-패턴\|분산 시간 패턴]] ★★★ | 램포트 시계, HLC, 시계 제한 대기 |
| [[../17-분산시스템패턴/09-클러스터-멤버십-관리\|클러스터 멤버십과 리더 관리]] ★★★ | 일관성 코어, 리스, 상태 감시, 가십, 자생적 리더 |
| [[../17-분산시스템패턴/10-노드-간-통신-패턴\|노드 간 통신 패턴]] ★★ | 단일 소켓 채널, 묶음 요청, 요청 파이프라인 |
| [[../17-분산시스템패턴/Practice-분산시스템패턴\|Practice 분산 시스템 패턴]] | 10문제 (5R·3A·2An) |

---

## 📝 Practice Notes

| 챕터 | 문제 수 | 링크 |
|------|--------|------|
| 컴퓨터구조 | 15 | [[../01-컴퓨터구조/Practice-컴퓨터구조\|Practice]] |
| 운영체제 | 15 | [[../02-운영체제/Practice-운영체제\|Practice]] |
| 자료구조 | 15 | [[../03-자료구조/Practice-자료구조\|Practice]] |
| 네트워크 | 15 | [[../04-네트워크/Practice-네트워크\|Practice]] |
| 데이터베이스 | 15 | [[../05-데이터베이스/Practice-데이터베이스\|Practice]] |
| 시스템설계 | 25 | [[../06-시스템설계/Practice-시스템설계\|Practice]] |
| Java | 16 | [[../07-Java/Practice-Java\|Practice]] |
| 소프트웨어 아키텍처 | 14 | [[../08-소프트웨어아키텍처/Practice-소프트웨어아키텍처\|Practice]] |
| 아키텍처 하드파트 | 15 | [[../09-아키텍처하드파트/Practice-아키텍처하드파트\|Practice]] |
| 카프카 | 15 | [[../10-카프카/Practice-카프카\|Practice]] |
| 애자일 아키텍처 | 15 | [[../11-애자일아키텍처/Practice-애자일아키텍처\|Practice]] |
| Spring 기초 | 10 | [[../12-Spring기초/Practice-Spring기초\|Practice]] |
| Spring Cloud MSA | 11 | [[../13-Spring클라우드-MSA/Practice-SpringMSA\|Practice]] |
| Spring Security | 10 | [[../14-Spring시큐리티/Practice-Spring시큐리티\|Practice]] |
| Spring Batch | 9 | [[../15-Spring배치/Practice-Spring배치\|Practice]] |
| 클린 아키텍처 | 10 | [[../16-클린아키텍처/Practice-클린아키텍처\|Practice 클린 아키텍처]] |
| 분산 시스템 패턴 | 10 | [[../17-분산시스템패턴/Practice-분산시스템패턴\|Practice]] |
| **합계** | **235** | |

---

## 🔧 Study Tools

- [[빠른-참조|빠른 참조 카드]] — 면접 직전 빠르게 훑어보기
- [[Exam-Traps|면접 함정 노트]] — 자주 헷갈리는 것들 정리

---

## 🏷️ Tag Index

| 태그 | 설명 |
|------|------|
| `#cs` | 모든 CS 노트 |
| `#computer-arch` | 컴퓨터 구조 |
| `#os` | 운영체제 |
| `#data-structure` | 자료구조 |
| `#network` | 네트워크 |
| `#database` | 데이터베이스 |
| `#system-design` | 시스템 설계 |
| `#java` | Java |
| `#software-architecture` | 소프트웨어 아키텍처 |
| `#kafka` | 아파치 카프카 |
| `#agile` | 애자일 아키텍처 |
| `#spring-security` | Spring Security |
| `#spring-batch` | Spring Batch |
| `#spring-cloud` | Spring Cloud MSA |
| `#clean-architecture` | Clean Architecture (Part 2–6) |
| `#programming-paradigm` | 구조적/객체지향/함수형 규율 |
| `#solid-principles` | SRP/OCP/LSP/ISP/DIP 면접 대비 |
| `#component-principles` | REP/CCP/CRP & ADP/SDP/SAP |
| `#architecture-boundary` | 의존성 규칙·경계·선택권 전략 |
| `#implementation-detail` | 세부사항·패키징 패턴 |
| `#distributed-systems` | 분산 시스템 전반, Patterns of Distributed Systems 전용 최상위 태그 |
| `#scaling-strategy` | 자원 한계·큐잉·stateless/stateful 분리 |
| `#resilience-pattern` | 리더 실패, 복제, 정족수 같은 복원력 패턴 |
| `#replication-pattern` | 로그 복제, 팔로워, 로우/하이 워터마크 |
| `#consensus` | Paxos, Raft, 2PC, 세대 시계 |
| `#partitioning` | 해시/범위 파티션, 리밸런스 |
| `#distributed-time` | 램포트/하이브리드 시계, clock bound wait |
| `#cluster-management` | Consistency core, gossip, lease, membership |
| `#network-io` | 단일 소켓 채널, 배치, 파이프라인 |
| `#practice` | 연습 문제 |
| `#moc` | 목차/대시보드 |

**태그 규칙**: 영어, 소문자, kebab-case. 분산 시스템 세부 태그(`#scaling-strategy`~`#network-io`)는 항상 `#distributed-systems`와 함께 붙인다.

---

## 🎯 Weak Areas

> 틀린 문제나 헷갈리는 개념을 여기에 기록하세요.

- [ ] 경계 선택권을 업무 속도와 연결해서 설명하기 → [[../16-클린아키텍처/04-클린-아키텍처-경계와-정책\|클린 아키텍처 경계와 정책]] → [[Exam-Traps#클린 아키텍처 함정]]

---

## 📌 Non-core Topic Policy

교재에 포함되지 않은 심화 주제 (Spring, JPA, Kubernetes 등)는 별도 노트로 관리.
