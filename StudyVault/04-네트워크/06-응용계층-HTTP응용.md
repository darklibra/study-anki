---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH05-6
keywords: cookie, session, cache, HTTPS, TLS, SSL, CORS, JWT, OAuth
---

# 응용 계층 — HTTP 응용 (★★★)

#cs #network #http #https #tls #cookie #cache

## Overview Table

| 개념 | 핵심 목적 |
|------|---------|
| 쿠키 | 클라이언트 상태 저장 (브라우저) |
| 세션 | 서버 상태 저장 |
| JWT | 토큰 기반 무상태 인증 |
| 캐시 | 중복 요청 최소화 |
| HTTPS/TLS | 암호화 + 인증 + 무결성 |
| CORS | 교차 출처 요청 제어 |

## 쿠키 (Cookie)

- **클라이언트(브라우저)에 저장**되는 작은 데이터
- HTTP 비상태(Stateless) 문제를 해결하는 방법

### 쿠키 흐름

```
1. 서버: Set-Cookie: session_id=abc123; HttpOnly; Secure; Max-Age=3600
2. 브라우저: 쿠키 저장
3. 다음 요청 시: Cookie: session_id=abc123 헤더에 자동 포함
```

### 쿠키 속성

| 속성 | 의미 |
|------|------|
| `HttpOnly` | JS에서 접근 불가 → XSS 방지 |
| `Secure` | HTTPS 연결에서만 전송 |
| `SameSite` | CSRF 방지 (Strict/Lax/None) |
| `Max-Age` | 만료까지의 초 수 |
| `Expires` | 만료 날짜 |
| `Domain` | 쿠키 적용 도메인 |
| `Path` | 쿠키 적용 경로 |

> [!warning] 쿠키 보안
> 쿠키는 클라이언트에 저장되므로 `HttpOnly`, `Secure`, `SameSite` 설정 필수

## 세션 vs 쿠키 vs JWT

| 항목 | 쿠키 | 세션 | JWT |
|------|------|------|-----|
| 저장 위치 | 클라이언트 | **서버** | 클라이언트 |
| 상태 | Stateful | Stateful | **Stateless** |
| 확장성 | 보통 | 낮음 (서버 메모리) | **높음** |
| 보안 | 취약 | 상대적으로 안전 | 서명으로 위변조 방지 |
| 만료 처리 | 클라이언트 | 서버 관리 | 토큰에 포함 |

### JWT (JSON Web Token)

```
Header.Payload.Signature

예: eyJhbGc...  . eyJ1c2Vy...  . signature
    (알고리즘)    (페이로드)     (서명)
```

- **서명(Signature)**: 서버 비밀키로 생성 → 위변조 감지
- **장점**: 서버에 상태 저장 불필요 (마이크로서비스 적합)
- **단점**: 토큰 탈취 시 즉시 무효화 어려움, 페이로드 평문(민감정보 금지)

## HTTP 캐시

- **중복 요청 최소화**, 응답 속도 향상

### Cache-Control 헤더

| 값 | 의미 |
|----|------|
| `max-age=3600` | 3600초 동안 캐시 유효 |
| `no-cache` | 캐시 사용 전 서버에 재검증 요청 |
| `no-store` | 캐시에 절대 저장하지 않음 |
| `private` | 브라우저만 캐시 (중간 프록시 불가) |
| `public` | CDN 등 중간 캐시 허용 |
| `must-revalidate` | 만료 후 반드시 재검증 |

### 캐시 재검증

```
1. ETag 방식:
   서버: ETag: "abc123"
   클라이언트: If-None-Match: "abc123" → 서버가 304 Not Modified 반환

2. Last-Modified 방식:
   서버: Last-Modified: Wed, 01 Jan 2025 00:00:00 GMT
   클라이언트: If-Modified-Since: ... → 변경 없으면 304
```

- **304 Not Modified**: 캐시 데이터 그대로 사용 가능 → 본문 전송 없음

## HTTPS & TLS

### HTTPS

- HTTP + **TLS(Transport Layer Security)** 암호화
- 포트: **443**

### TLS가 제공하는 3가지

1. **기밀성(Confidentiality)**: 대칭키 암호화로 데이터 암호화
2. **무결성(Integrity)**: MAC으로 데이터 변조 감지
3. **인증(Authentication)**: 인증서로 서버 신원 확인

### TLS 핸드셰이크 (TLS 1.2 기준)

```
클라이언트                          서버
    │──── ClientHello (지원 암호화) ─→│
    │←─── ServerHello (선택 암호화) ──│
    │←─── Certificate (서버 인증서) ──│
    │←─── ServerHelloDone ─────────│
    │──── ClientKeyExchange ───────→│  (대칭키 교환)
    │──── ChangeCipherSpec ────────→│
    │──── Finished ───────────────→│
    │←─── ChangeCipherSpec ─────────│
    │←─── Finished ─────────────────│
    │                               │
    └───── 암호화 통신 시작 ──────────┘
```

> [!tip] TLS 1.3
> 핸드셰이크를 1-RTT로 단축 (1.2는 2-RTT). 0-RTT 재연결 지원.

### 공개키 암호화 vs 대칭키 암호화

| | 공개키(비대칭) | 대칭키 |
|-|--------------|--------|
| 키 수 | 공개키 + 개인키 | 하나의 비밀키 |
| 속도 | **느림** | **빠름** |
| 용도 | **키 교환**, 인증 | 실제 데이터 암호화 |
| 예시 | RSA, ECDSA | AES, ChaCha20 |

**TLS에서**: 공개키 암호화로 **대칭키를 안전하게 교환** → 이후 빠른 대칭키로 통신

### SSL 인증서 (X.509)

- **CA(Certificate Authority, 인증기관)** 가 발급
- 서버 공개키 + 도메인 정보 + CA 서명 포함
- 브라우저는 신뢰된 CA 목록 보유 → 서명 검증

## CORS (Cross-Origin Resource Sharing)

- **다른 출처(Origin)의 리소스** 요청을 제어하는 브라우저 정책
- **출처(Origin)** = scheme + host + port

```
https://www.example.com:443
│       │                │
scheme  host             port
```

### Preflight 요청

브라우저가 실제 요청 전 **OPTIONS 메서드**로 사전 확인:

```
클라이언트 → OPTIONS /api/data HTTP/1.1
              Origin: https://app.example.com
              Access-Control-Request-Method: POST

서버 → HTTP/1.1 200 OK
        Access-Control-Allow-Origin: https://app.example.com
        Access-Control-Allow-Methods: POST, GET
```

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| 쿠키 XSS 방지 속성 | **HttpOnly** |
| 쿠키 CSRF 방지 속성 | **SameSite** |
| JWT 저장 위치 | **클라이언트** (Stateless) |
| Cache-Control no-cache vs no-store | no-cache=**재검증 후 사용**, no-store=**저장 금지** |
| 304 상태 코드 | **Not Modified** (캐시 사용 가능) |
| TLS가 보장하는 것 | **기밀성, 무결성, 인증** |
| HTTPS 포트 | **443** |
| CORS 사전 요청 메서드 | **OPTIONS** |

## Related Notes
- [[05-응용계층-HTTP기초]]
- [[07-프록시와-로드밸런싱]]
- [[../05-데이터베이스/01-데이터베이스-개요]]
