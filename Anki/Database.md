---
tags:
  - database
  - consistency
---
TARGET DECK: Database.Core

제3정규형(3NF)은 모든 비키 속성이 {1:기본 키 전체에만 함수적으로 종속}하고 {2:다른 비키 속성에 종속되지 않도록} 스키마를 설계한다.
<!--ID: 1772211012734-->


B+Tree 인덱스는 {1:O(log n)} 탐색 비용과 {2:연결 리스트 형태의 잎 노드}로 범위 스캔을 지원해 구글/메타 인터뷰에서 자주 요구되는 인덱스 설계를 뒷받침한다.
<!--ID: 1772211012735-->


Repeatable Read 격리는 {1:동일 트랜잭션 안에서 같은 행을 재조회할 때 값이 변하지 않음}을 보장하지만 {2:Phantom Read}는 기본적으로 차단하지 못한다.
<!--ID: 1772211012736-->


MVCC 저장소는 각 기록에 {1:논리 타임스탬프 버전}을 붙여 {2:읽기 작업이 잠금 없이 일관된 스냅샷}을 확보하도록 한다.
<!--ID: 1772211012737-->


Write-Ahead Logging(WAL)은 데이터 페이지를 디스크에 쓰기 전에 {1:로그 레코드를 먼저 Durable하게 기록}해 장애 발생 시 {2:Redo/Undo 재생}이 가능하도록 만든다.
<!--ID: 1772211012738-->


Raft 합의는 항목이 {1:리더 포함 과반수 서버에 복제}되어야 커밋되며, 이는 [[MSA(MicroServices Architecture)]]의 Saga 보상 로직보다 강한 일관성을 제공한다.
<!--ID: 1772211012739-->


Consistent Hashing 샤딩은 노드 증감 시 {1:전체 키의 약 1/n만 재배치}되도록 설계되어 [[Kafka]] 토픽 파티션 리밸런싱 비용을 억제한다.
<!--ID: 1772211012740-->


트랜잭션 ACID에서 {1:원자성(Atomicity)}은 All-or-Nothing(전부 성공 또는 전부 롤백)을, {2:격리성(Isolation)}은 동시에 실행되는 트랜잭션들이 서로 간섭하지 않음을 보장한다. WAL(Write-Ahead Logging)은 데이터 페이지보다 {3:로그 레코드를 먼저 Durable하게 기록}해 장애 시 Redo/Undo로 지속성(Durability)을 구현한다.
<!--ID: 1772457439789-->



인덱스는 {1:B+ 트리로 O(log n) 탐색}을 제공하지만 오히려 성능을 악화시키는 경우가 있다: (1) {2:낮은 카디널리티}(성별 등) 컬럼, (2) INSERT/UPDATE/DELETE가 빈번한 테이블, (3) 소량 데이터, (4) `UPPER(name)` 같은 {3:함수를 인덱스 컬럼에 적용}하면 인덱스가 무효화된다.
<!--ID: 1772457439844-->



정규화 단계: {1:1NF}는 모든 속성을 원자값으로(반복 그룹 제거), {2:2NF}는 1NF + 복합키 일부에만 종속되는 부분 함수 종속 제거, {3:3NF}는 2NF + 비키 속성이 다른 비키 속성에 종속하는 이행 종속 제거다. 조회 성능이 쓰기보다 훨씬 중요하면 JOIN 비용 절감을 위해 역정규화(Denormalization)를 적용한다.
<!--ID: 1772457439847-->



트랜잭션 격리 수준에서 MySQL InnoDB 기본값인 {1:REPEATABLE READ}는 같은 트랜잭션 내 재조회 시 값 불변을 보장하고 MVCC로 Phantom Read도 방지한다. READ COMMITTED는 {2:Dirty Read는 방지하나 Non-Repeatable Read가 발생}하고, 완전한 직렬 실행은 {3:SERIALIZABLE}로만 보장되며 성능 저하가 있다.
<!--ID: 1772457439850-->



{1:클러스터형(Clustered) 인덱스}는 테이블 데이터를 인덱스 순서로 물리적 정렬하며 테이블당 {2:1개만} 가능하다(InnoDB 기본키가 자동 생성). {3:비클러스터형 인덱스}는 별도 B+ 트리 구조에 데이터 위치 포인터를 저장해 여러 개 생성 가능하나 기본키 조회가 한 번 더 필요하다.
<!--ID: 1772457439854-->



Redis {1:Sorted Set}의 `ZADD`/`ZREVRANGE`/`ZREVRANK`는 점수(score) 기반 정렬을 O(log n)으로 제공해 {2:실시간 랭킹 시스템}을 구현한다. In-Memory이므로 RDBMS의 `COUNT/ORDER BY`보다 수백 배 빠르고, {3:TTL(Time-To-Live)} 설정으로 캐시 자동 만료도 지원한다.
<!--ID: 1772457439857-->



{1:해시 기반 샤딩}은 `hash(userID) % N`으로 데이터를 균등 분산해 범위 기반 샤딩의 {2:핫스팟(Hot Spot)} 문제를 방지하지만 노드 수 변경 시 대규모 데이터 재분배가 필요하다. Consistent Hashing을 적용하면 노드 추가/제거 시 {3:약 1/N만 재배치}된다.
<!--ID: 1772457439860-->



CAP 정리에서 분산 시스템은 {1:Consistency(일관성), Availability(가용성), Partition Tolerance(분리 내성)} 세 속성 중 네트워크 파티션 발생 시 {2:C 또는 A} 중 하나만 선택 가능하다. HBase/MongoDB는 {3:CP}(일관성+분리 내성), Cassandra는 AP(가용성+분리 내성)에 해당한다.
<!--ID: 1772457439863-->



{1:RDBMS}는 고정 스키마·외래키·ACID 완전 지원·복잡한 쿼리(JOIN)에 적합하고, {2:NoSQL}은 유연한 스키마·수평 확장 용이·대규모 분산 데이터에 적합하다. 선택 기준: 정형 데이터와 강한 일관성이 필요하면 RDBMS, 유연한 스키마와 Scale-Out이 중요하면 {3:NoSQL}이다.
<!--ID: 1772457439867-->



{1:후보 키(Candidate Key)}는 레코드를 유일하게 식별하는 최소 필드 집합으로 유일성+최소성을 만족한다. 여러 후보 키 중 {2:기본 키(Primary Key)}로 선택된 하나는 NOT NULL + UNIQUE가 강제되며 테이블당 1개다. 기본 키가 되지 못한 나머지 후보 키는 {3:대체 키(Alternate Key)}다.
<!--ID: 1772457439871-->



파일 시스템 대신 DBMS를 사용하면 {1:데이터 중복 최소화(정규화)·무결성 보장(제약 조건)·동시 접근 제어(트랜잭션)·빠른 검색(인덱스)}이 가능하다. MongoDB는 BSON 형태 {2:Document DB}로 스키마 유연성과 수평 확장에 유리하고, Redis는 {3:In-Memory Key-Value Store}로 캐시·세션·분산 락·실시간 랭킹에 활용된다.
<!--ID: 1772457439875-->



{1:Dirty Read}는 미커밋 데이터를 읽는 것으로 {2:READ COMMITTED}부터 방지된다. {3:Non-Repeatable Read}는 같은 행 재조회 시 값이 달라지는 것으로 {4:REPEATABLE READ}부터 방지된다.
<!--ID: 1772556109913-->


{1:Phantom Read}는 같은 조건 재조회 시 INSERT/DELETE로 행 수가 달라지는 것으로 {2:SERIALIZABLE}만 완전 방지한다. MySQL InnoDB는 {3:MVCC}로 REPEATABLE READ에서도 Phantom Read를 대부분 방지하지만 표준 기준으로는 REPEATABLE READ에서 발생 가능하다.
<!--ID: 1772556109915-->


`WHERE id NOT IN (서브쿼리)`에서 서브쿼리 결과에 {1:NULL이 포함되면 모든 비교가 UNKNOWN이 되어 결과가 빈 집합}이 된다. 해결: {2:NOT EXISTS}를 사용하거나 서브쿼리에 `WHERE 컬럼 IS NOT NULL` 추가.
<!--ID: 1772556109918-->


ORM의 N+1 문제는 목록 1번 조회 후 각 항목에 대해 {1:N번 추가 쿼리}가 실행되는 것이다. JPA에서 `@OneToMany` 기본값은 {2:LAZY Loading}이어서 발생하며, `{3:fetch join}` 또는 `@EntityGraph`로 한 번의 JOIN으로 해결한다.
<!--ID: 1772556109921-->


{1:커버링 인덱스}는 쿼리에 필요한 모든 컬럼이 인덱스에 포함돼 {2:테이블 접근 없이} 인덱스만으로 결과를 반환한다. EXPLAIN에서 `{3:Extra: Using index}`가 표시되면 적용된 것이며, `SELECT *`은 인덱스에 없는 컬럼을 요구해 커버링이 무너진다.
<!--ID: 1772556109924-->


SQL 논리적 실행 순서는 {1:FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT}이다. SELECT가 늦게 실행되므로 {2:WHERE에서 SELECT alias 사용이 불가}하며, 집계 함수 조건은 {3:HAVING}에서만 사용 가능하다.
<!--ID: 1772556109927-->


역정규화(Denormalization)는 {1:JOIN 감소와 조회 성능}을 위해 중복 데이터를 의도적으로 추가한다. 적용 기준: {2:읽기가 쓰기보다 압도적으로 많고 JOIN이 성능 병목으로 측정·확인}됐을 때만 적용한다. 단점: {3:갱신 이상(Update Anomaly)} 가능성과 쓰기 성능 저하.
<!--ID: 1772556109929-->


`RANK() OVER (PARTITION BY dept ORDER BY salary DESC)`에서 동점자는 {1:같은 순위}를 받고 다음 순위를 건너뛴다. `{2:DENSE_RANK()}`는 건너뜀 없는 연속 순위, `{3:ROW_NUMBER()}`는 동점 관계없이 고유 번호를 부여한다. `PARTITION BY`는 GROUP BY와 달리 {4:행을 유지한 채 그룹별 집계}를 계산한다.
<!--ID: 1772556109932-->


DB 데드락 발생 시 DBMS는 {1:대기 그래프에서 사이클을 탐지}하고 비용이 낮은 트랜잭션을 {2:Victim으로 선택해 롤백}한다. 애플리케이션은 {3:재시도 로직(Retry)}을 구현해야 데드락으로 인한 실패를 자동 복구할 수 있다.
<!--ID: 1772634131357-->


은행 시스템처럼 {1:강한 일관성(ACID)과 복잡한 JOIN}이 필요하면 RDBMS, 채팅·IoT처럼 {2:높은 쓰기 처리량과 수평 확장}이 필요하면 Cassandra(AP·칼럼 패밀리), 상품 카탈로그처럼 {3:유연한 스키마}가 필요하면 MongoDB(Document DB)를 선택한다.
<!--ID: 1772634131358-->


인덱스가 무효화되는 3가지 케이스: 컬럼에 {1:함수 적용}(`YEAR(created_at)`), 앞쪽 {2:와일드카드}(`LIKE '%김'`), {3:타입 불일치}(`user_id = '123'` when INT 타입).
<!--ID: 1772674610029-->


