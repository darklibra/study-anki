---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH05-5
keywords: HTTP, DNS, URI, URL, method, status code, header, request, response
---

# 응용 계층 — HTTP 기초 (★★★)

#cs #network #http #dns #uri

## Overview Table

| 개념 | 핵심 |
|------|------|
| DNS | 도메인 → IP 주소 변환 (UDP 53) |
| HTTP 메서드 | GET/POST/PUT/PATCH/DELETE |
| 상태 코드 | 1xx/2xx/3xx/4xx/5xx |
| HTTP 버전 | 1.0 → 1.1 → 2.0 → 3.0 |

## DNS (Domain Name System)

- **도메인 이름 → IP 주소** 변환
- UDP 53번 포트 (응답 512B 초과 시 TCP)

### DNS 계층 구조

```
.                          (Root DNS)
 └── com.                  (TLD - Top Level Domain)
      └── google.com.      (Authoritative DNS)
           └── www.google.com.  (호스트)
```

### DNS 조회 과정

```
1. 브라우저 캐시 확인
2. OS 캐시 확인 (/etc/hosts)
3. Local DNS 서버 (ISP 제공) 확인
4. Root DNS 서버 → TLD 서버 → Authoritative DNS 서버 재귀 조회
5. IP 반환 → 캐시 저장 (TTL 기간 동안)
```

**재귀적 조회** vs **반복적 조회**:
- 재귀(Recursive): 클라이언트가 Local DNS에게 "알아서 찾아와"
- 반복(Iterative): Local DNS가 Root→TLD→Authoritative 순서로 직접 물어봄 (실제 방식)

### DNS 레코드 타입

| 레코드 | 용도 |
|--------|------|
| **A** | 도메인 → IPv4 주소 |
| **AAAA** | 도메인 → IPv6 주소 |
| **CNAME** | 도메인 → 다른 도메인 (별칭) |
| **MX** | 메일 서버 주소 |
| **NS** | 네임서버 주소 |
| **TXT** | 문자열 정보 (SPF, DKIM 등) |

## URI vs URL vs URN

```
URI (Uniform Resource Identifier) — 상위 개념
 ├── URL: 리소스 위치 (http://example.com/path?q=1)
 └── URN: 리소스 이름 (urn:isbn:0451450523)
```

### URL 구조

```
https://www.example.com:443/path/to/page?key=value&key2=v2#section
│      │                 │  │            │                  │
scheme host              port path       query              fragment
```

- **scheme**: 프로토콜 (http, https, ftp)
- **host**: 도메인 또는 IP
- **port**: 포트 번호 (http=80, https=443 기본값 생략 가능)
- **path**: 리소스 경로
- **query**: 쿼리 파라미터 (`?` 시작, `&`로 구분)
- **fragment**: 페이지 내 특정 위치 (`#`, 서버에 전송 안 됨)

## HTTP (HyperText Transfer Protocol)

- **비상태(Stateless)**: 각 요청은 독립적, 이전 상태 기억 안 함
- **비연결(Connectionless)**: 기본적으로 요청-응답 후 연결 종료 (HTTP/1.0)
  - HTTP/1.1부터 **Keep-Alive** (지속 연결) 기본

### HTTP 요청 구조

```
GET /index.html HTTP/1.1          ← 요청 라인 (메서드 경로 버전)
Host: www.example.com             ← 헤더
Accept: text/html
User-Agent: Mozilla/5.0
                                  ← 빈 줄 (헤더 끝)
[요청 본문 - GET은 없음]
```

### HTTP 응답 구조

```
HTTP/1.1 200 OK                   ← 상태 라인
Content-Type: text/html; charset=UTF-8  ← 헤더
Content-Length: 1234

<!DOCTYPE html>...                ← 응답 본문
```

## HTTP 메서드

| 메서드 | 용도 | 멱등성 | 안전성 |
|--------|------|--------|--------|
| **GET** | 리소스 조회 | ✅ | ✅ |
| **POST** | 리소스 생성 | ❌ | ❌ |
| **PUT** | 리소스 전체 교체 | ✅ | ❌ |
| **PATCH** | 리소스 일부 수정 | ❌ (일반적) | ❌ |
| **DELETE** | 리소스 삭제 | ✅ | ❌ |
| **HEAD** | 헤더만 조회 (본문 없음) | ✅ | ✅ |
| **OPTIONS** | 지원 메서드 확인 | ✅ | ✅ |

> [!important] 멱등성 vs 안전성
> - **멱등성(Idempotent)**: 동일 요청을 여러 번 해도 결과가 같음
> - **안전성(Safe)**: 서버 상태를 변경하지 않음

## HTTP 상태 코드

| 코드 | 분류 | 주요 예시 |
|------|------|---------|
| **1xx** | 정보 | 100 Continue |
| **2xx** | 성공 | 200 OK, 201 Created, 204 No Content |
| **3xx** | 리다이렉션 | 301 Moved Permanently, 302 Found, 304 Not Modified |
| **4xx** | 클라이언트 오류 | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed |
| **5xx** | 서버 오류 | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

## HTTP 버전 비교

| 버전 | 주요 특징 |
|------|---------|
| HTTP/1.0 | 요청마다 새 TCP 연결 |
| HTTP/1.1 | **Keep-Alive** 지속 연결, **파이프라이닝**, HOL 블로킹 문제 |
| HTTP/2.0 | **멀티플렉싱** (HOL 블로킹 해결), **헤더 압축**(HPACK), **서버 푸시**, 단일 TCP |
| HTTP/3.0 | **UDP 기반 QUIC**, 연결 수립 빠름(0-RTT), 독립 스트림 |

> [!tip] HOL 블로킹 (Head-Of-Line Blocking)
> HTTP/1.1에서 앞 요청이 막히면 뒤 요청이 대기. HTTP/2는 멀티플렉싱으로 해결.
> 단, HTTP/2도 TCP 레벨 HOL 블로킹 존재 → HTTP/3(QUIC)로 해결.

## 주요 HTTP 헤더

### 요청 헤더

| 헤더 | 의미 |
|------|------|
| `Host` | 요청 대상 서버 도메인 |
| `User-Agent` | 클라이언트 정보 (브라우저, OS) |
| `Accept` | 클라이언트가 처리 가능한 미디어 타입 |
| `Authorization` | 인증 정보 (Bearer token 등) |
| `Cookie` | 저장된 쿠키 전송 |
| `Content-Type` | 요청 본문 타입 |

### 응답 헤더

| 헤더 | 의미 |
|------|------|
| `Content-Type` | 응답 본문 타입 (MIME) |
| `Content-Length` | 응답 본문 크기 (바이트) |
| `Set-Cookie` | 쿠키 설정 |
| `Cache-Control` | 캐시 정책 |
| `Location` | 리다이렉트 목적지 URL |

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| DNS 포트 | **UDP 53** |
| HTTP 기본 포트 | **80** |
| HTTPS 기본 포트 | **443** |
| GET vs POST | GET=조회(멱등), POST=생성(비멱등) |
| 401 vs 403 | 401=**미인증**(Unauthorized), 403=**권한 없음**(Forbidden) |
| 301 vs 302 | 301=**영구 이동**, 302=**임시 이동** |
| HTTP/2 특징 | **멀티플렉싱**, 헤더 압축, 서버 푸시 |
| HTTP 비상태 의미 | 각 요청은 **독립적**, 이전 요청 기억 안 함 |

## Related Notes
- [[04-전송계층-TCP-UDP]]
- [[06-응용계층-HTTP응용]]
- [[01-네트워크-개요]]
