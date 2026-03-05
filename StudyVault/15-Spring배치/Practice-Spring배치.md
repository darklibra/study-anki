---
tags:
  - spring-batch
  - practice
  - chunk
  - job
  - step
source_pdf: 스프링배치 완벽가이드.pdf
---

# Practice — Spring Batch 연습 문제

---

## Q1. JobInstance와 JobExecution의 차이는? 동일 JobParameters로 재실행하면 무슨 일이?

> [!answer]- 정답 보기
> - **JobInstance**: 논리적 실행 단위. `Job + JobParameters` 조합으로 식별됨. 예: "2024년 1월 정산 Job"
> - **JobExecution**: 물리적 실행 한 번. 동일 JobInstance를 재실행할 때마다 새로운 JobExecution이 생성됨.
>
> **동일 JobParameters로 재실행 시**:
> - 이전 JobExecution 상태가 `COMPLETED`이면 → `JobInstanceAlreadyCompleteException` 발생하여 재실행 거부
> - 이전 JobExecution 상태가 `FAILED`이면 → 동일 JobInstance로 재시작 가능 (새 JobExecution 생성, ExecutionContext 복원)
>
> 해결책: `JobParametersIncrementer` 사용 (`RunIdIncrementer`)하여 매 실행마다 고유한 파라미터 추가

---

## Q2. Chunk 처리에서 ItemProcessor가 null을 반환하면 어떻게 되는가?

> [!answer]- 정답 보기
> `ItemProcessor.process()`가 `null`을 반환하면 **해당 아이템은 필터링(drop)되어 ItemWriter로 전달되지 않습니다**.
>
> 활용 예시:
> - 유효하지 않은 데이터 필터링 (null 반환으로 조용히 스킵)
> - 조건에 따른 선택적 처리
>
> ```java
> @Override
> public CustomerDto process(Customer customer) throws Exception {
>     if (!customer.isActive()) {
>         return null; // 비활성 사용자는 무시 (Writer로 전달되지 않음)
>     }
>     return new CustomerDto(customer); // 활성 사용자만 변환
> }
> ```
>
> 참고: `StepExecution.filterCount`에 필터링된 건수가 기록됩니다.

---

## Q3. JdbcCursorItemReader와 JdbcPagingItemReader 중 재시작(restart) 안전성이 높은 것은? 이유는?

> [!answer]- 정답 보기
> **`JdbcPagingItemReader`가 재시작 안전성이 더 높습니다.**
>
> 이유:
> - `JdbcCursorItemReader`: DB 커서를 열어 순차적으로 읽음. 실패 후 재시작 시 커서 위치를 복원할 방법이 없어 처음부터 다시 읽음.
> - `JdbcPagingItemReader`: 현재 처리 중인 페이지 번호를 `ExecutionContext`에 저장함. 재시작 시 마지막 저장된 페이지부터 재개 가능.
>
> 추가적으로:
> - `JdbcCursorItemReader`는 Thread-safe하지 않아 Multi-threaded Step에서 사용 불가
> - `JdbcPagingItemReader`는 Thread-safe하여 Multi-threaded Step에서 사용 가능

---

## Q4. Skip과 Retry를 함께 설정했을 때 처리 순서는?

> [!answer]- 정답 보기
> 아이템 처리 실패 시 다음 순서로 처리됩니다:
>
> ```
> 1. 예외 발생
> 2. Retry 가능한 예외? AND retryLimit 이하? → 재시도
> 3. Retry 한도 초과 OR Skip 가능한 예외 → 현재 Chunk 롤백
> 4. 실패한 Chunk를 Single-item 모드로 재처리 (건 단위)
> 5. 각 건에서 실패 시:
>    - skipLimit 이하 → 해당 건 Skip (SkipListener 호출)
>    - skipLimit 초과 → Step 실패 (JobExecution FAILED)
> ```
>
> 핵심: **Retry가 먼저, Skip은 나중**. Retry 한도를 모두 소진한 후에야 Skip으로 넘어갑니다.

---

## Q5. Partitioning에서 Manager Step과 Worker Step의 역할 차이를 설명하라.

> [!answer]- 정답 보기
> - **Manager Step**: 단일 스레드에서 실행. `Partitioner.partition(gridSize)`를 호출하여 데이터를 N개의 파티션으로 분할. 각 파티션의 범위 정보를 `ExecutionContext`에 저장. `PartitionHandler`를 통해 Worker Step들을 실행.
>
> - **Worker Step**: 각 파티션마다 독립적으로 실행. Manager가 설정한 `ExecutionContext`에서 자신의 데이터 범위(예: minId, maxId)를 읽어 해당 범위의 데이터만 처리.
>
> ```
> Manager: partition() → {partition0: {minId:1, maxId:100},
>                          partition1: {minId:101, maxId:200}, ...}
>
> Worker: @StepScope @Value("#{stepExecutionContext['minId']}") Long minId
>         → 자신의 범위만 처리
> ```
>
> 장점: 대용량 데이터를 분할하여 병렬로 처리하므로 처리 시간을 1/N으로 단축 가능.

---

## Q6. ExecutionContext를 사용하는 목적과 Job vs Step 범위 차이는?

> [!answer]- 정답 보기
> **목적**: 배치 실행 중 상태(체크포인트)를 영속화하여 실패 후 재시작 시 중단 지점부터 재개하기 위함.
>
> **Job 범위 ExecutionContext** (`JobExecution.getExecutionContext()`):
> - Job 내 모든 Step에서 접근 가능
> - `BATCH_JOB_EXECUTION_CONTEXT` 테이블에 저장
> - Job이 완료될 때까지 유지
>
> **Step 범위 ExecutionContext** (`StepExecution.getExecutionContext()`):
> - 해당 Step 내에서만 유효
> - `BATCH_STEP_EXECUTION_CONTEXT` 테이블에 저장
> - Step 재시작 시 복원됨 (예: PagingItemReader가 현재 페이지 번호 저장)
>
> ```java
> // Step ExecutionContext에 현재 위치 저장 (ItemStream 구현 시)
> @Override
> public void update(ExecutionContext executionContext) {
>     executionContext.putLong("current.page", currentPage);
> }
> ```

---

## Q7. Multi-threaded Step에서 FlatFileItemReader를 사용하면 안 되는 이유와 대안은?

> [!answer]- 정답 보기
> **이유**: `FlatFileItemReader`는 내부에 현재 읽은 라인 위치(상태)를 유지합니다. 멀티 스레드 환경에서 여러 스레드가 동시에 `read()`를 호출하면 상태가 경쟁 조건(race condition)에 처해 **중복 처리나 데이터 누락**이 발생합니다.
>
> **대안**:
> 1. `SynchronizedItemStreamReader`로 래핑 (동기화 보장, 성능 저하):
>    ```java
>    new SynchronizedItemStreamReader<>(flatFileItemReader)
>    ```
>
> 2. `JdbcPagingItemReader` 사용 (Thread-safe한 DB 기반 Reader)
>
> 3. `JpaPagingItemReader` 사용
>
> 일반 원칙: Multi-threaded Step에서는 **Thread-safe한 ItemReader**를 사용해야 합니다.

---

## Q8. @EnableBatchProcessing 없이 Spring Batch 5에서 자동 구성이 동작하는 이유는?

> [!answer]- 정답 보기
> **Spring Batch 5**부터 Spring Boot Auto-configuration이 기본으로 적용됩니다.
>
> Spring Boot의 `spring-boot-autoconfigure` 모듈에 `BatchAutoConfiguration`이 포함되어 있으며, classpath에 Spring Batch가 있으면 자동으로 활성화됩니다.
>
> 자동 구성이 제공하는 것:
> - DataSource Bean이 있으면 `JdbcJobRepository` 자동 생성
> - `PlatformTransactionManager` 자동 구성
> - `JobLauncher` 자동 생성
> - `JobRegistryBeanPostProcessor` 자동 등록
>
> Spring Batch 4에서 5로 마이그레이션 시 주의:
> - `@EnableBatchProcessing`을 제거하면 Auto-configuration이 동작
> - 반대로 `@EnableBatchProcessing`을 명시하면 Auto-configuration이 **비활성화**됨 (직접 구성 시 사용)

---

## Q9. Tasklet 방식과 Chunk 방식의 차이점과 각각 언제 사용하는가?

> [!answer]- 정답 보기
> | 구분 | Tasklet | Chunk |
> |------|---------|-------|
> | 처리 단위 | 단일 트랜잭션 전체 | commit-interval 단위 트랜잭션 |
> | 적합한 작업 | 파일 이동, 초기화, 단순 쿼리 | 대용량 데이터 읽기-처리-쓰기 |
> | 구현 방식 | `Tasklet.execute()` 반환값으로 반복/완료 제어 | Reader → Processor → Writer 파이프라인 |
> | 메모리 | 전체 데이터를 메모리에 로드 가능 | 청크 단위로 메모리 효율적 |
>
> ```java
> // Tasklet: 파일 삭제 등 단순 작업
> .tasklet((contribution, chunkContext) -> {
>     Files.delete(Path.of("/tmp/old_data.csv"));
>     return RepeatStatus.FINISHED;
> }, transactionManager)
>
> // Chunk: 대용량 CSV → DB 적재
> .<Customer, Customer>chunk(100, transactionManager)
>     .reader(csvReader())
>     .processor(validationProcessor())
>     .writer(jdbcWriter())
> ```

---

## Related Concepts

- [[01-배치-아키텍처]] — Job, JobInstance, JobExecution, ExecutionContext
- [[02-Chunk-기반-처리]] — ItemReader/Processor/Writer, Skip/Retry
- [[03-Job-Flow-확장]] — 조건부 실행, 병렬 처리, Partitioning
