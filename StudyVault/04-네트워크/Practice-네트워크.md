---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH05
keywords: practice, network, TCP, HTTP, DNS, IP, proxy, load balancing
---

# 네트워크 Practice (15 questions)

#practice #network

## Related Concepts
- [[01-네트워크-개요]]
- [[02-물리-데이터링크계층]]
- [[03-네트워크계층-IP]]
- [[04-전송계층-TCP-UDP]]
- [[05-응용계층-HTTP기초]]
- [[06-응용계층-HTTP응용]]
- [[07-프록시와-로드밸런싱]]

> [!hint]- 핵심 패턴 (클릭하여 보기)
> | Keyword | Answer |
> |---------|--------|
> | TCP 연결 | SYN → SYN+ACK → ACK |
> | TCP 종료 | FIN → ACK → FIN → ACK |
> | DNS 포트 | UDP 53 |
> | MAC vs IP | MAC=같은 네트워크, IP=다른 네트워크 |
> | L4 vs L7 LB | L4=IP+포트, L7=URL/헤더 |

---

## Question 1 - TCP 3-way Handshake [recall]
> TCP 3-way Handshake의 각 단계와 목적을 설명하세요.

> [!answer]- 정답 보기
> 1. **SYN**: 클라이언트가 서버에 연결 요청 + 시퀀스 번호(seq=x) 전송
> 2. **SYN+ACK**: 서버가 수락 + 자신의 시퀀스 번호(seq=y) 전송 + 클라이언트 seq 확인(ack=x+1)
> 3. **ACK**: 클라이언트가 서버 seq 확인(ack=y+1)
>
> **목적**: 양방향 통신을 위해 두 방향의 시퀀스 번호를 교환·확인. 최소 3회 왕복 필요.

---

## Question 2 - TCP vs UDP [analysis]
> 실시간 화상회의 애플리케이션에서 TCP 대신 UDP를 사용하는 이유를 설명하세요.

> [!answer]- 정답 보기
> 화상회의는 **낮은 레이턴시**가 핵심. TCP는 패킷 손실 시 재전송 대기 → 지연 발생. 약간의 패킷 손실(화질 저하)은 허용 가능하지만 지연은 치명적. UDP는 신뢰성 없지만 빠른 전송 → **실시간성 우선**. 애플리케이션 레벨에서 직접 오류 처리(QUIC 등).

---

## Question 3 - DNS 조회 과정 [recall]
> 브라우저에 `www.google.com`을 입력했을 때 DNS 조회 과정을 순서대로 설명하세요.

> [!answer]- 정답 보기
> 1. **브라우저 캐시** 확인
> 2. **OS 캐시** 확인 (/etc/hosts 포함)
> 3. **Local DNS(ISP) 서버** 조회
> 4. Local DNS가 **Root DNS** → **TLD(.com) DNS** → **Authoritative DNS** 순서로 반복 조회
> 5. `www.google.com`의 IP 주소 반환
> 6. 결과 캐시 저장 (TTL 기간)
>
> DNS는 기본적으로 **UDP 53번 포트** 사용.

---

## Question 4 - ARP [recall]
> ARP(Address Resolution Protocol)가 필요한 이유와 동작 방식을 설명하세요.

> [!answer]- 정답 보기
> IP는 네트워크 계층(논리 주소), 실제 전송은 데이터링크 계층의 **MAC 주소** 필요. ARP는 **IP → MAC 주소 변환**.
>
> 동작:
> 1. A가 B의 IP는 알지만 MAC 모름
> 2. ARP Request **브로드캐스트**: "192.168.1.2 MAC이 뭐야?"
> 3. B가 ARP Reply **유니캐스트**: "내 MAC은 AA:BB:CC..."
> 4. A의 ARP 캐시에 저장

---

## Question 5 - NAT [application]
> 가정의 공유기(NAT)가 어떻게 여러 기기가 하나의 공인 IP를 사용하게 하는지 설명하세요.

> [!answer]- 정답 보기
> **NAPT(Network Address Port Translation)** 사용:
> - 내부: `192.168.1.100:5000 → 외부: 203.0.113.1:40001`
> - 내부: `192.168.1.101:5001 → 외부: 203.0.113.1:40002`
>
> 공유기가 NAT 테이블을 관리. 응답 패킷이 오면 포트 번호로 내부 기기를 찾아 전달. **IPv4 주소 고갈** 해결책. 단점: 외부에서 직접 내부 접속 불가 → 포트 포워딩 필요.

---

## Question 6 - HTTP 메서드 멱등성 [analysis]
> HTTP PUT과 PATCH의 차이점과 멱등성 여부를 설명하세요.

> [!answer]- 정답 보기
> - **PUT**: 리소스 **전체 교체**. 멱등성 O (같은 요청 반복해도 결과 동일)
> - **PATCH**: 리소스 **일부 수정**. 멱등성 경우에 따라 다름 (증가 연산이면 비멱등)
>
> 예: `PUT /users/1 {"name":"Kim"}` → 사용자 전체를 `{name:Kim}`으로 교체
> `PATCH /users/1 {"name":"Kim"}` → name 필드만 Kim으로 변경

---

## Question 7 - HTTP 상태 코드 [recall]
> 401과 403 상태 코드의 차이를 설명하고, 각 상황의 예시를 드세요.

> [!answer]- 정답 보기
> - **401 Unauthorized**: **인증되지 않음** (로그인 안 한 상태)
>   - 예: 로그인하지 않고 마이페이지 접근
>   - 해결: `Authorization` 헤더에 유효한 자격증명 제공
>
> - **403 Forbidden**: **인증됐지만 권한 없음**
>   - 예: 일반 사용자가 관리자 페이지 접근
>   - 해결: 권한 있는 계정으로 재로그인

---

## Question 8 - HTTPS/TLS [recall]
> TLS 핸드셰이크 과정과 공개키/대칭키 암호화를 각각 어떻게 활용하는지 설명하세요.

> [!answer]- 정답 보기
> **TLS 핸드셰이크**:
> 1. ClientHello (지원 암호화 목록)
> 2. ServerHello + **인증서(공개키 포함)** 전송
> 3. 클라이언트가 CA로 인증서 검증
> 4. **공개키 암호화**로 대칭키(Pre-Master Secret) 교환
> 5. 이후 빠른 **대칭키(AES)**로 실제 데이터 암호화
>
> 공개키는 느리지만 키 교환에만 사용. 대칭키로 실제 통신.

---

## Question 9 - 쿠키 보안 [application]
> XSS와 CSRF 공격으로부터 쿠키를 보호하는 방법을 설명하세요.

> [!answer]- 정답 보기
> **XSS 방어**: `HttpOnly` 속성 → JS에서 `document.cookie` 접근 불가
>
> **CSRF 방어**: `SameSite` 속성
> - `Strict`: 같은 출처 요청에만 쿠키 포함
> - `Lax`: 안전한 방법(GET)의 외부 링크만 허용
> - CSRF 토큰 함께 사용 권장
>
> 추가로 `Secure`: HTTPS에서만 전송

---

## Question 10 - HTTP/2 vs HTTP/1.1 [recall]
> HTTP/2의 멀티플렉싱이 HTTP/1.1의 HOL 블로킹 문제를 어떻게 해결하는지 설명하세요.

> [!answer]- 정답 보기
> **HTTP/1.1**: 하나의 TCP 연결에서 응답이 순서대로 와야 함. 앞 요청이 느리면 뒤 요청이 대기 → **HOL 블로킹(Head-Of-Line Blocking)**.
>
> **HTTP/2 멀티플렉싱**: 하나의 TCP 연결에서 **여러 요청/응답을 동시에** 처리. 스트림으로 분리. 앞 요청이 늦어도 뒤 요청 먼저 응답 가능.
>
> 단, TCP 레벨 HOL 블로킹은 남음 → **HTTP/3(QUIC)** 가 UDP 기반으로 완전 해결.

---

## Question 11 - 로드밸런싱 세션 [application]
> 세션을 사용하는 웹 서버를 로드밸런싱할 때 발생하는 문제와 해결책을 설명하세요.

> [!answer]- 정답 보기
> **문제**: 사용자 A의 첫 요청이 서버1로 → 세션 생성. 두 번째 요청이 서버2로 → 세션 없음 → 로그인 필요
>
> **해결책**:
> 1. **IP Hash** 로드밸런싱: 같은 IP → 항상 같은 서버 (Sticky Session)
> 2. **중앙 세션 저장소**: Redis 등에 세션 저장 → 모든 서버가 공유
> 3. **JWT 사용**: 세션리스(Stateless) → 어느 서버로 가도 토큰 검증 가능 (권장)

---

## Question 12 - CORS [application]
> CORS가 발생하는 이유와 서버에서 해결하는 방법을 설명하세요.

> [!answer]- 정답 보기
> **CORS 발생 이유**: 브라우저의 **SOP(Same-Origin Policy)** — 다른 출처(scheme+host+port)의 리소스 요청을 기본 차단.
>
> 예: `https://app.com`에서 `https://api.example.com` API 호출 → 다른 출처 → 차단
>
> **해결**: 서버에서 응답 헤더 추가:
> ```
> Access-Control-Allow-Origin: https://app.com
> Access-Control-Allow-Methods: GET, POST
> ```
> 브라우저가 이 헤더를 확인하고 허용.

---

## Question 13 - IPv4 vs IPv6 [recall]
> IPv6가 IPv4를 대체해야 하는 이유와 주요 차이점 3가지를 설명하세요.

> [!answer]- 정답 보기
> **이유**: IPv4 주소(32비트, 약 43억 개) 고갈
>
> **주요 차이점**:
> 1. **주소 크기**: IPv4=32비트, IPv6=**128비트** (사실상 무한)
> 2. **NAT 불필요**: IPv6는 모든 기기에 공인 주소 부여 가능
> 3. **헤더 단순화**: IPv4=가변 길이, IPv6=**고정 40바이트** (처리 빠름)
> 추가: IPv6는 IPSec 기본 내장, 체크섬 제거(상위 계층 위임)

---

## Question 14 - 포워드 vs 리버스 프록시 [recall]
> 포워드 프록시와 리버스 프록시의 차이를 위치와 역할 관점에서 설명하세요.

> [!answer]- 정답 보기
> | | 포워드 프록시 | 리버스 프록시 |
> |-|-------------|-------------|
> | 위치 | 클라이언트 앞 | 서버 앞 |
> | 대행 대상 | 클라이언트 요청 | 서버 응답 |
> | 숨기는 대상 | **클라이언트 IP** | **서버 구조** |
> | 주요 용도 | 접근 제어, VPN | 로드밸런싱, SSL 종료, 캐싱 |
> | 예시 | 학교/기업 인터넷 제어 | Nginx, AWS ALB |

---

## Question 15 - WebSocket [application]
> HTTP와 WebSocket의 차이점을 설명하고, WebSocket이 필요한 상황을 예시로 드세요.

> [!answer]- 정답 보기
> | | HTTP | WebSocket |
> |-|------|-----------|
> | 통신 방향 | 단방향 (클라이언트 → 서버) | **양방향** |
> | 연결 | 요청-응답 후 종료 | **지속 연결** |
> | 실시간성 | 폴링 필요 | 즉시 푸시 |
>
> **WebSocket 사용 상황**:
> - 채팅 (메시지 즉시 전달)
> - 온라인 게임 (실시간 위치 동기화)
> - 주식/코인 가격 실시간 업데이트
> - 협업 툴 (Google Docs 실시간 편집)
>
> 시작: HTTP `Upgrade` 요청 → 서버가 `101 Switching Protocols` → WebSocket 연결

---

> [!summary]- 패턴 요약 (클릭하여 보기)
> | Keyword | Answer |
> |---------|--------|
> | TCP 3-way | SYN → SYN+ACK → ACK |
> | 멱등성 메서드 | GET, PUT, DELETE, HEAD |
> | 401 vs 403 | 미인증 vs 권한없음 |
> | HttpOnly | XSS 방어 |
> | SameSite | CSRF 방어 |
> | HTTP/2 핵심 | 멀티플렉싱 |
> | 로드밸런싱+세션 | IP Hash 또는 Redis |
