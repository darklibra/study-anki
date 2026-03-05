---
tags:
  - spring-batch
  - job-flow
  - parallel
  - partitioning
source_pdf: 스프링배치 완벽가이드.pdf
part: Chapter 4–6, 11–13
keywords:
  - Flow
  - Decision
  - Partitioning
  - Multi-threaded Step
  - Remote Chunking
  - Async
---

# 03 Job Flow 제어와 확장

---

## 1. Job Flow 제어

### 순차 실행

```java
@Bean
public Job sequentialJob(JobRepository jobRepository,
                         Step step1, Step step2, Step step3) {
    return new JobBuilder("sequentialJob", jobRepository)
        .start(step1)
        .next(step2)
        .next(step3)
        .build();
}
```

### 조건부 실행 (ExitStatus 기반 분기)

```java
@Bean
public Job conditionalJob(JobRepository jobRepository) {
    return new JobBuilder("conditionalJob", jobRepository)
        .start(step1())
            .on("COMPLETED").to(step2())    // 성공 시
            .on("FAILED").to(failureStep()) // 실패 시
            .on("*").to(defaultStep())      // 나머지 모든 상태
        .from(step2())
            .on("*").end()                  // 어떤 상태든 종료
        .end()
        .build();
}
```

### ExitStatus 커스터마이징

```java
@Bean
public Step customExitStep(JobRepository jobRepository,
                           PlatformTransactionManager tm) {
    return new StepBuilder("customExitStep", jobRepository)
        .tasklet((contribution, chunkContext) -> {
            // 비즈니스 로직 실행 후 커스텀 ExitStatus 설정
            contribution.setExitStatus(new ExitStatus("CUSTOM_STATUS"));
            return RepeatStatus.FINISHED;
        }, tm)
        .build();
}
```

### JobExecutionDecider를 이용한 분기

```java
public class CustomDecider implements JobExecutionDecider {
    @Override
    public FlowExecutionStatus decide(JobExecution jobExecution,
                                     StepExecution stepExecution) {
        if (isWeekend()) {
            return new FlowExecutionStatus("WEEKEND");
        }
        return FlowExecutionStatus.COMPLETED;
    }
}

// Job 설정에서 사용
@Bean
public Job deciderJob(JobRepository jobRepository, CustomDecider decider) {
    return new JobBuilder("deciderJob", jobRepository)
        .start(initialStep())
        .next(decider)
            .on("WEEKEND").to(weekendStep())
            .on("COMPLETED").to(weekdayStep())
        .end()
        .build();
}
```

### Job Flow 분기 다이어그램

```
     [Step1] ─── COMPLETED ──→ [Step2] ──→ [End]
         │
         └─── FAILED ──────→ [FailureStep] ──→ [End (FAILED)]

     [Step1] ─── COMPLETED ──→ [Decider]
                                  ├── WEEKEND ──→ [WeekendStep]
                                  └── WEEKDAY ──→ [WeekdayStep]
```

---

## 2. 병렬 처리 전략

### 병렬 처리 전략 비교

| 전략 | 적합한 경우 | Thread-safe 요구 | 구현 복잡도 |
|------|------------|-----------------|-------------|
| Multi-threaded Step | 대용량 단일 Step, 빠른 처리 | ItemReader가 Thread-safe 해야 함 | 낮음 |
| Parallel Flows | 독립적인 Step들을 병렬 실행 | 각 Step 독립적이어야 함 | 중간 |
| Partitioning (Local) | 데이터를 분할하여 병렬 처리 | Partitioner + PartitionHandler 구현 필요 | 높음 |
| Remote Chunking | 처리 로직이 분산되어야 할 때 | 메시지 큐 인프라 필요 | 매우 높음 |

### Multi-threaded Step

```java
@Bean
public Step multiThreadedStep(JobRepository jobRepository,
                              PlatformTransactionManager tm) {
    return new StepBuilder("multiThreadedStep", jobRepository)
        .<Customer, Customer>chunk(100, tm)
        .reader(pagingItemReader()) // Thread-safe한 Reader 사용 (Paging)
        .writer(itemWriter())
        .taskExecutor(new SimpleAsyncTaskExecutor()) // 비동기 실행
        .throttleLimit(4)  // 최대 4개 스레드 동시 실행
        .build();
}
```

> [!warning] Multi-threaded Step에서 Stateful ItemReader 사용 위험
> `FlatFileItemReader`나 `JdbcCursorItemReader`는 상태를 내부에 유지(Stateful)하므로 **Thread-safe하지 않습니다**. Multi-threaded Step에서 사용하면 같은 데이터를 중복 처리하거나 데이터 손실이 발생할 수 있습니다.
>
> - 안전: `JdbcPagingItemReader`, `JpaPagingItemReader`, `SynchronizedItemStreamReader`로 래핑
> - 불가: `FlatFileItemReader`, `JdbcCursorItemReader` (SynchronizedItemStreamReader로 래핑 필요)

### Parallel Flows (독립적 Step 병렬 실행)

```java
@Bean
public Job parallelFlowJob(JobRepository jobRepository,
                           TaskExecutor taskExecutor) {
    // 두 Flow를 독립적으로 병렬 실행
    Flow flow1 = new FlowBuilder<SimpleFlow>("flow1")
        .start(step1())
        .build();

    Flow flow2 = new FlowBuilder<SimpleFlow>("flow2")
        .start(step2())
        .next(step3())
        .build();

    return new JobBuilder("parallelFlowJob", jobRepository)
        .start(new FlowBuilder<SimpleFlow>("parallelFlow")
            .split(taskExecutor)
            .add(flow1, flow2)
            .build())
        .end()
        .build();
}
```

---

## 3. Partitioning (파티셔닝)

### 파티셔닝 구조

```
                  Manager Step (단일 스레드)
                  Partitioner.partition()
                 /          |           \
          ┌────────┐  ┌────────┐  ┌────────┐
          │Worker  │  │Worker  │  │Worker  │
          │Step(0) │  │Step(1) │  │Step(2) │
          │ID:1-100│  │ID:101- │  │ID:201- │
          │        │  │200     │  │300     │
          └────────┘  └────────┘  └────────┘
          병렬 실행 (LocalPartitionHandler 기준)
```

### Partitioner 구현

```java
public class RangePartitioner implements Partitioner {
    @Override
    public Map<String, ExecutionContext> partition(int gridSize) {
        Map<String, ExecutionContext> result = new HashMap<>();

        long totalCount = customerRepository.count();
        long rangeSize = (totalCount / gridSize) + 1;

        long start = 0;
        for (int i = 0; i < gridSize; i++) {
            ExecutionContext context = new ExecutionContext();
            context.putLong("minId", start);
            context.putLong("maxId", start + rangeSize - 1);
            result.put("partition" + i, context);
            start += rangeSize;
        }
        return result;
    }
}
```

### Partitioned Job 설정

```java
@Bean
public Step managerStep(JobRepository jobRepository) {
    return new StepBuilder("managerStep", jobRepository)
        .partitioner("workerStep", rangePartitioner())
        .step(workerStep())
        .partitionHandler(partitionHandler())
        .build();
}

@Bean
public TaskExecutorPartitionHandler partitionHandler() {
    TaskExecutorPartitionHandler handler = new TaskExecutorPartitionHandler();
    handler.setStep(workerStep());
    handler.setTaskExecutor(new SimpleAsyncTaskExecutor());
    handler.setGridSize(4); // 4개 파티션
    return handler;
}

@Bean
@StepScope // 파티션별로 다른 범위 파라미터 사용
public JdbcPagingItemReader<Customer> workerReader(
        @Value("#{stepExecutionContext['minId']}") Long minId,
        @Value("#{stepExecutionContext['maxId']}") Long maxId) {
    // minId ~ maxId 범위의 데이터만 읽기
    ...
}
```

---

## 4. Remote Chunking

### 아키텍처

```
Manager (읽기 담당)              Worker들 (처리+쓰기 담당)
    │                                   │
    ├── ItemReader (데이터 읽기)         │
    │                                   │
    └──→ [메시지 큐 / Spring Integration] ──→ Worker 1
                                        ├──→ Worker 2
                                        └──→ Worker 3

         Worker가 처리 후 결과 반환 → Manager 집계
```

**Remote Chunking 특징**:
- Manager가 Item을 읽어 메시지 큐에 전송
- Worker들이 큐에서 읽어 ItemProcessor + ItemWriter 실행
- 읽기는 빠른데 **처리/쓰기가 병목**인 경우에 적합
- Spring Integration + 메시지 브로커 (RabbitMQ, ActiveMQ, Kafka) 필요

---

## 5. Step 리스너

```java
// StepExecutionListener
public class LoggingStepListener implements StepExecutionListener {
    @Override
    public void beforeStep(StepExecution stepExecution) {
        log.info("Step 시작: {}", stepExecution.getStepName());
    }

    @Override
    public ExitStatus afterStep(StepExecution stepExecution) {
        log.info("Step 완료: readCount={}, writeCount={}",
            stepExecution.getReadCount(), stepExecution.getWriteCount());
        return stepExecution.getExitStatus(); // 변경하지 않으면 그대로 반환
    }
}

// Step에 리스너 등록
@Bean
public Step monitoredStep(JobRepository jobRepository,
                          PlatformTransactionManager tm) {
    return new StepBuilder("monitoredStep", jobRepository)
        .<Customer, Customer>chunk(100, tm)
        .reader(reader())
        .writer(writer())
        .listener(new LoggingStepListener())
        .listener(new LoggingChunkListener())
        .build();
}
```

### 리스너 종류

| 리스너 | 콜백 메서드 | 사용 목적 |
|--------|------------|-----------|
| `StepExecutionListener` | `beforeStep`, `afterStep` | Step 시작/종료 로깅, ExitStatus 변경 |
| `ChunkListener` | `beforeChunk`, `afterChunk`, `afterChunkError` | 청크 단위 모니터링 |
| `ItemReadListener` | `beforeRead`, `afterRead`, `onReadError` | 읽기 오류 처리 |
| `ItemProcessListener` | `beforeProcess`, `afterProcess`, `onProcessError` | 처리 오류 처리 |
| `ItemWriteListener` | `beforeWrite`, `afterWrite`, `onWriteError` | 쓰기 오류 처리 |

---

## 6. JobParametersIncrementer와 재시작

### JobParametersIncrementer

```java
// 자동으로 run.id 파라미터를 증가시켜 매번 새 JobInstance 생성
@Bean
public Job incrementingJob(JobRepository jobRepository) {
    return new JobBuilder("incrementingJob", jobRepository)
        .incrementer(new RunIdIncrementer())
        .start(step1())
        .build();
}
```

### Step 실행 제어

```java
@Bean
public Step controlledStep(JobRepository jobRepository,
                           PlatformTransactionManager tm) {
    return new StepBuilder("controlledStep", jobRepository)
        .<Customer, Customer>chunk(100, tm)
        .reader(reader())
        .writer(writer())
        .startLimit(3)              // 최대 3번만 실행 허용
        .allowStartIfComplete(true) // COMPLETED 상태여도 재실행 허용
        .build();
}
```

---

## 7. 핵심 요약

```
Job Flow 전략:
  순차: .start().next()
  조건부: .on("상태").to(step)
  Decider: FlowExecutionStatus 반환으로 동적 분기

병렬 처리 선택 기준:
  - 단일 Step 대용량 → Multi-threaded Step (Thread-safe Reader 필수)
  - 독립적인 Step 여러 개 → Parallel Flows
  - 데이터 분할 병렬 처리 → Partitioning
  - 처리 로직 분산 → Remote Chunking

Partitioning: Manager(파티션 분할) + Worker(실제 처리) 패턴
```

## Related Notes

- [[01-배치-아키텍처]] — Job, Step, JobRepository
- [[02-Chunk-기반-처리]] — ItemReader/Processor/Writer, Skip/Retry
- [[Practice-Spring배치]] — 연습 문제
