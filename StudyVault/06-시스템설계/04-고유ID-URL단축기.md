---
tags:
  - system-design
  - distributed-id
  - url-shortener
source_pdf: 가상 면접 사례로 배우는 대규모 시스템 설계 기초.pdf
part: "7장 분산 시스템을 위한 유일 ID 생성기 설계, 8장 URL 단축기 설계"
keywords: [snowflake, UUID, auto-increment, base62, redirect, bloom-filter]
---

# 고유 ID 생성기 & URL 단축기

## 분산 유일 ID 생성기

### 요구사항 (면접 질문)
- ID는 유일해야 함
- 숫자로만 구성 (64비트)
- 날짜순 정렬 가능 (시간 기반)
- 초당 10,000개 이상 생성 가능

### 4가지 접근법 비교

| 방식 | 유일성 | 정렬 가능 | 분산 확장 | 단점 |
|------|--------|----------|----------|------|
| DB auto_increment | ✅ | ✅ | ❌ (단일 DB) | SPOF |
| UUID | ✅ | ❌ | ✅ | 128비트, 무작위 |
| 티켓 서버 | ✅ | ✅ | ⚠️ | SPOF |
| **Snowflake** | ✅ | ✅ | ✅ | 시계 동기화 의존 |

### Twitter Snowflake

```
64비트 구조:
[부호 비트: 1bit][타임스탬프: 41bit][데이터센터: 5bit][서버: 5bit][일련번호: 12bit]
```

| 필드 | 비트 | 설명 |
|------|------|------|
| 부호 | 1 | 항상 0 (양수) |
| 타임스탬프 | 41 | epoch(ms) — 약 69년 사용 가능 |
| 데이터센터 ID | 5 | 최대 2^5 = 32개 |
| 서버 ID | 5 | 데이터센터당 2^5 = 32개 서버 |
| 일련번호 | 12 | 서버당 ms당 2^12 = 4096개 ID |

**총 초당 생성**: 32 × 32 × 4096 × 1000ms = 4,194,304,000개/초

> [!important] 타임스탬프 + 일련번호 → 시간순 정렬 가능
> 같은 ms 내 여러 ID → 일련번호로 정렬

> [!warning] 시계 동기화 (Clock Synchronization)
> - 서버 간 시계 차이 → ID 충돌 가능
> - 해결: NTP (Network Time Protocol) 사용
> - 시계 역행(clock backward): 일련번호 사용 or 대기 처리

---

## URL 단축기 설계

### 개략적 규모 추정

```
쓰기: 1억 URL/일 = 1,160 TPS
읽기: 쓰기의 10배 = 11,600 TPS (읽기 > 쓰기가 압도적)
10년 보관: 1억 × 365 × 10 = 3,650억 레코드
용량: 3,650억 × 100B = 36.5TB
```

### API 설계

```
POST /api/v1/data/shorten
  Request: { "longUrl": "https://example.com/very-long-url" }
  Response: { "shortUrl": "https://tinyurl.com/y7ke-ocwj" }

GET /{shortUrl}
  → 301 Moved Permanently (or 302 Found)
```

> [!tip] 301 vs 302 리디렉션 선택
> - **301**: 영구 이동 → 브라우저 캐시 → 서버 부하 감소, 분석 불가
> - **302**: 임시 이동 → 매번 서버 방문 → 트래픽 분석 가능
> 분석이 중요하면 **302** 선택

### URL 단축 알고리즘: Base62 변환

```
단축 URL = {도메인}/{6자리 해시값}
문자셋: [0-9a-zA-Z] = 62개
6자리로 표현 가능한 URL 수: 62^6 = 56,800,235,584 (약 567억 개)

변환 과정:
1. 긴 URL 수신
2. 이미 저장된 URL? → 기존 단축 URL 반환
3. 새 URL → 유일한 ID 생성 (Snowflake) → Base62 인코딩
4. {단축 URL: URL_ID, 긴 URL} → DB 저장
5. 단축 URL 반환

ID 11157 → Base62 → "2TX"
```

### DB 스키마

```sql
URL 테이블:
| id (PK, BIGINT) | shortUrl (VARCHAR) | longUrl (VARCHAR) | createdAt |

-- 인덱스: shortUrl에 인덱스 (읽기 최적화)
-- 읽기 10배 많음 → shortUrl 기반 조회 최적화
```

### 전체 아키텍처

```
클라이언트
   │ POST /shorten
   ↓
로드밸런서
   ↓
웹 서버 (Stateless)
   │ 캐시 조회 (Redis: shortUrl → longUrl)
   │ 캐시 MISS → DB 조회
   ↓
DB (MySQL)

GET /{shortUrl}:
   클라이언트 → 웹서버 → 캐시 (Redis) → 없으면 DB
   → 301/302 리디렉션
```

> [!tip] 성능 최적화
> - **읽기 캐시**: 자주 접근하는 단축 URL을 Redis에 캐싱 (LRU eviction)
> - **DB 읽기 복제**: 읽기가 10배 많으므로 슬레이브 DB 추가

### 면접 단계별 접근법

```
1단계: 요구사항 확인
  - 읽기/쓰기 TPS, URL 수명, 분석 필요 여부

2단계: 개략적 설계
  - API 엔드포인트, 리디렉션 방식, DB 스키마

3단계: 상세 설계
  - ID 생성 방식 (Snowflake/DB auto-increment)
  - URL 인코딩 방식 (Base62/MD5)
  - 캐시 전략

4단계: 마무리
  - Rate limiting, Analytics, 확장 전략
```

## Related Notes
- [[03-안정해시와-키값저장소|안정 해시 & KV 저장소]]
- [[05-웹크롤러-알림시스템|웹 크롤러 & 알림 시스템]]
- [[../05-데이터베이스/03-SQL|SQL]]
