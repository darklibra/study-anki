---
type: exam-traps
title: CS 기술 면접 함정 노트
---

# CS 기술 면접 — 함정 노트 (Exam Traps)

#cs #dashboard #exam-traps

> 면접에서 자주 헷갈리는 개념들. 틀리기 쉬운 함정 위주로 정리.

---

## 컴퓨터 구조 함정 → [[../01-컴퓨터구조/03-CPU|CPU]]

> [!warning]- 파이프라인 해저드 구분
> - **데이터 해저드**: 이전 명령 결과가 아직 준비 안 됨 → 전방전달·버블삽입으로 해결
> - **제어 해저드**: 분기 결과 모름 → 분기 예측으로 해결
> - **구조적 해저드**: 자원 충돌 (동시에 같은 하드웨어 사용)
> 혼동 주의: "제어 해저드 해결 = 전방전달" → ❌ (전방전달은 데이터 해저드 해결)

> [!warning]- Write-Through vs Write-Back
> - **Write-Through**: 캐시에 쓸 때 **즉시** 메모리에도 씀 → 일관성 O, 느림
> - **Write-Back**: 캐시에만 쓰고 나중에 메모리 업데이트 → 빠름, 비일관성 위험
> 혼동: "Write-Back이 더 안전하다" → ❌ (데이터 손실 위험. Write-Through가 더 안전)

> [!warning]- DRAM vs SRAM
> - **DRAM**: 주 메모리, 저렴, 대용량, 느림, **주기적 재충전 필요**
> - **SRAM**: 캐시, 비쌈, 소용량, 빠름, **재충전 불필요**
> 함정: "RAM = DRAM" → 대부분 맞지만 캐시는 SRAM

---

## 운영체제 함정 → [[../02-운영체제/03-동기화와-교착상태|동기화와 교착상태]]

> [!warning]- 프로세스 vs 스레드
> - 프로세스: 독립된 메모리 공간 (코드·데이터·힙·스택 각자)
> - 스레드: **코드·데이터·힙 공유**, 스택만 독립
> 함정: "스레드는 모든 메모리를 공유" → ❌ (스택은 독립)

> [!warning]- 교착상태 4조건 — 모두 성립해야 교착상태
> 상호배제·점유대기·비선점·순환대기 **4가지 모두** 동시 성립 시 교착상태
> 함정: "하나만 제거해도 교착상태 불가" → ✅ (예방 전략의 핵심)

> [!warning]- 뮤텍스 vs 세마포어
> - 뮤텍스: **소유권** 있음 (잠근 스레드만 해제 가능), 바이너리
> - 세마포어: 소유권 없음, **카운팅** 가능 (여러 개 허용), 다른 스레드도 해제 가능
> 함정: "세마포어로 뮤텍스 구현 가능" → ✅ (하지만 소유권 없어서 프로그래밍 오류 위험)

> [!warning]- 페이지 교체 OPT
> - OPT(최적): 미래에 **가장 오래 사용 안 될** 페이지 교체
> - **이론적** 알고리즘. 미래를 알아야 해서 실제 구현 불가
> - 비교 기준으로만 사용

---

## 자료구조 함정 → [[../03-자료구조/05-트리|트리]]

> [!warning]- BST 시간복잡도
> BST 탐색·삽입·삭제: **O(log n)은 균형 트리일 때만!**
> 정렬된 데이터 삽입 → 편향 트리 → **O(n)**
> 함정: "BST는 항상 O(log n)" → ❌

> [!warning]- 힙과 BST 혼동
> - **힙**: 부모-자식 간에만 크기 관계. 형제 간 관계 없음. 최솟/최댓값 O(1)
> - **BST**: 왼쪽 < 루트 < 오른쪽. 정렬된 순서로 순회 가능
> 함정: "힙은 정렬된 구조" → ❌ (힙에서 중위 순회는 정렬 순서 아님)

> [!warning]- BFS vs DFS 자료구조
> - **BFS**: 큐(Queue) 사용
> - **DFS**: 스택(Stack) 또는 재귀 사용
> 함정: "DFS = 큐" → ❌

> [!warning]- 다익스트라 음수 가중치
> 다익스트라: **양수 가중치만** 가능. 음수 있으면 틀린 결과.
> 음수 가중치 → **벨만-포드** 사용

---

## 네트워크 함정 → [[../04-네트워크/04-전송계층-TCP-UDP|TCP/UDP]]

> [!warning]- TCP 종료: 4-way인 이유
> 3-way와 달리 4-way인 이유: 수신 측이 **데이터를 모두 보낸 후** FIN을 보내야 하므로 ACK와 FIN을 따로 보냄.
> (3-way에서 SYN+ACK를 같이 보낸 것과 다름)

> [!warning]- TIME_WAIT 상태
> 클라이언트(연결 종료 요청한 쪽)에 생김. **마지막 ACK 유실 대비**.
> 2MSL(Maximum Segment Lifetime) 동안 대기.
> 함정: "서버에 TIME_WAIT" → ❌ (먼저 FIN 보낸 쪽에 생김)

> [!warning]- 흐름 제어 vs 혼잡 제어
> - **흐름 제어**: 수신자와 송신자 간. 수신 버퍼 오버플로 방지 (슬라이딩 윈도우)
> - **혼잡 제어**: 네트워크 전체. 라우터 버퍼 오버플로 방지 (Slow Start)
> 함정: "혼잡 제어 = 수신자 버퍼 보호" → ❌

> [!warning]- ARP vs DNS
> - **ARP**: IP → MAC 주소 변환 (같은 네트워크 내, Layer 2/3)
> - **DNS**: 도메인 → IP 주소 변환 (응용 계층, UDP 53)
> 함정: "ARP = 도메인 변환" → ❌

> [!warning]- 401 vs 403
> - **401 Unauthorized**: 인증 안 됨 (로그인 필요)
> - **403 Forbidden**: 인증됐지만 권한 없음 (접근 거부)
> 아이러니: 401의 이름이 Unauthorized인데 실제로는 Unauthenticated 의미

> [!warning]- HTTP/2 멀티플렉싱
> HTTP/2가 TCP HOL 블로킹을 **애플리케이션 레벨**에서 해결.
> 하지만 **TCP 레벨 HOL 블로킹은 여전히 존재** → HTTP/3(QUIC)가 해결.

---

## 데이터베이스 함정 → [[../05-데이터베이스/01-데이터베이스-개요|데이터베이스 개요]]

> [!warning]- 격리 수준 구분
> | 수준 | 방지하는 것 |
> |------|-----------|
> | READ COMMITTED | Dirty Read만 방지 |
> | REPEATABLE READ | Dirty Read + Non-Repeatable Read |
> | SERIALIZABLE | 3가지 모두 방지 |
> 함정: "REPEATABLE READ = Phantom Read 방지" → ❌ (MySQL InnoDB는 MVCC로 일부 방지하지만 표준상은 아님)

> [!warning]- TRUNCATE vs DELETE
> - **TRUNCATE**: DDL, 롤백 불가, 트리거 발동 안 함, 빠름
> - **DELETE**: DML, 롤백 가능, 트리거 발동, WHERE 조건 사용 가능
> 함정: "TRUNCATE는 DROP과 같다" → ❌ (TRUNCATE는 구조 유지, DROP은 테이블 자체 삭제)

> [!warning]- NOT IN with NULL
> ```sql
> WHERE id NOT IN (SELECT user_id FROM orders)
> -- orders.user_id에 NULL이 있으면 → 빈 결과 반환!
> ```
> 이유: `NULL`과의 모든 비교는 `UNKNOWN` → NOT IN이 항상 False
> 해결: **NOT EXISTS** 사용

> [!warning]- 인덱스 사용 안 되는 경우
> - `WHERE UPPER(name) = 'KIM'` → 함수 적용 → 인덱스 무효
> - `WHERE name LIKE '%김'` → 앞 와일드카드 → 인덱스 무효
> - `WHERE user_id = '123'` → 타입 불일치 → 인덱스 무효
> 공통 원칙: **인덱스 컬럼을 변형하면 인덱스 무효화**

> [!warning]- CAP 정리
> P(Partition Tolerance)는 분산 시스템에서 **항상 필요** → 실제 선택은 C vs A
> 함정: "CA 시스템을 만들 수 있다" → ❌ (단일 서버라면 가능하지만 분산 시스템에서는 불가)

> [!warning]- 클러스터드 인덱스 수
> 테이블당 클러스터드 인덱스는 **1개뿐** (데이터의 물리적 순서는 하나)
> MySQL InnoDB에서 PK가 없으면 자동으로 내부 row_id 사용
