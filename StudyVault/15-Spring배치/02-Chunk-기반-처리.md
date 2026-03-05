---
tags:
  - spring-batch
  - chunk
  - ItemReader
  - ItemProcessor
  - ItemWriter
source_pdf: 스프링배치 완벽가이드.pdf
part: Chapter 7–10
keywords:
  - Chunk
  - ItemReader
  - ItemProcessor
  - ItemWriter
  - commit-interval
  - skip
  - retry
---

# 02 Chunk 기반 처리

---

## 1. Chunk 기반 처리 모델

```
┌─────────────────────────────────────────────────────┐
│                  Chunk Processing                   │
│                                                     │
│  ItemReader → ItemProcessor → ItemWriter            │
│  (1건씩 읽기)  (1건씩 처리)    (chunk 단위 쓰기)     │
│                                                     │
│  commit-interval(청크 크기): 예) 10건 읽어서 한번에 Write│
└─────────────────────────────────────────────────────┘
```

### Chunk 처리 상세 흐름

```
Step 시작
  │
  └──→ 반복: (ItemReader.read() → null이 될 때까지)
         │
         ├── ItemReader.read() → Item 1건 반환 (null 반환 시 Step 종료)
         │
         ├── ItemProcessor.process(item) → 변환 또는 필터링 (null 반환 시 스킵)
         │
         ├── commit-interval 건수 도달 시:
         │     ItemWriter.write(List<Item>) → 청크 단위 쓰기
         │     트랜잭션 커밋
         │
         └── null 반환 시:
               남은 아이템 Writer로 전달
               트랜잭션 커밋
               Step 완료
```

### Step 설정 예시

```java
@Bean
public Step chunkStep(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager) {
    return new StepBuilder("chunkStep", jobRepository)
        .<Customer, Customer>chunk(10, transactionManager) // commit-interval: 10
        .reader(customerItemReader())
        .processor(customerItemProcessor())
        .writer(customerItemWriter())
        .build();
}
```

---

## 2. ItemReader 구현체

### 역할 비교

| 구현체 | 소스 | 특징 |
|--------|------|------|
| `FlatFileItemReader` | CSV, TSV 파일 | DelimitedLineTokenizer, BeanWrapperFieldSetMapper |
| `StaxEventItemReader` | XML 파일 | StAX 이벤트 기반 파싱 |
| `JsonItemReader` | JSON 배열 파일 | Jackson ObjectMapper |
| `JdbcCursorItemReader` | RDB (커서) | 스트리밍, Thread-safe 아님, 빠름 |
| `JdbcPagingItemReader` | RDB (페이징) | 재시작 안전, Thread-safe, 약간 느림 |
| `JpaPagingItemReader` | JPA | JPA 쿼리 기반 페이징 |
| `ItemReaderAdapter` | 기존 서비스 | 기존 메서드를 ItemReader로 래핑 |

### FlatFileItemReader 예시

```java
@Bean
public FlatFileItemReader<Customer> customerItemReader() {
    return new FlatFileItemReaderBuilder<Customer>()
        .name("customerItemReader")
        .resource(new ClassPathResource("customers.csv"))
        .delimited()
            .delimiter(",")
            .names("id", "name", "email", "age")
        .fieldSetMapper(new BeanWrapperFieldSetMapper<>() {{
            setTargetType(Customer.class);
        }})
        .linesToSkip(1) // 헤더 한 줄 건너뜀
        .build();
}
```

### JdbcCursorItemReader vs JdbcPagingItemReader 비교

| 항목 | JdbcCursorItemReader | JdbcPagingItemReader |
|------|---------------------|---------------------|
| 방식 | DB 커서 (스트리밍) | 페이지 단위 쿼리 |
| Thread-safe | 아님 | Thread-safe |
| 재시작 안전성 | 낮음 (커서 위치 잃음) | 높음 (페이지 번호로 재시작) |
| 성능 | 빠름 (단일 쿼리) | 약간 느림 (페이지마다 쿼리) |
| 멀티스레드 사용 | 불가 | 가능 |

> [!tip] Paging Reader가 재시작에 더 유리한 이유
> `JdbcCursorItemReader`는 DB 커서를 열어 순차적으로 읽는데, 실패 후 재시작 시 커서를 복원할 방법이 없습니다.
>
> `JdbcPagingItemReader`는 `ExecutionContext`에 현재 페이지 번호를 저장하므로, 재시작 시 마지막으로 처리한 페이지부터 재개할 수 있습니다.

### JdbcPagingItemReader 예시

```java
@Bean
public JdbcPagingItemReader<Customer> pagingReader(DataSource dataSource,
                                                    PagingQueryProvider queryProvider) {
    return new JdbcPagingItemReaderBuilder<Customer>()
        .name("pagingReader")
        .dataSource(dataSource)
        .queryProvider(queryProvider)
        .parameterValues(Map.of("status", "ACTIVE"))
        .pageSize(100)
        .rowMapper(new BeanPropertyRowMapper<>(Customer.class))
        .build();
}
```

---

## 3. ItemProcessor 구현체

```java
@FunctionalInterface
public interface ItemProcessor<I, O> {
    @Nullable
    O process(@NonNull I item) throws Exception;
    // null 반환 시 해당 아이템은 필터링되어 Writer로 전달되지 않음
}
```

### 주요 구현체

| 구현체 | 설명 | 예시 |
|--------|------|------|
| 커스텀 구현 | 직접 변환/필터링 로직 작성 | `implements ItemProcessor<Customer, CustomerDto>` |
| `CompositeItemProcessor` | 여러 Processor를 체인으로 연결 | processor1 → processor2 → ... |
| `ValidatingItemProcessor` | JSR-303/Bean Validation 적용 | `@NotNull`, `@Email` 검증 후 실패 시 SkipException |
| `BeanValidatingItemProcessor` | `LocalValidatorFactoryBean` 기반 검증 | Spring Boot 기본 Validator 사용 |
| `ClassifierCompositeItemProcessor` | 아이템 타입/조건에 따라 다른 Processor 적용 | if Premium → PremiumProcessor |

### CompositeItemProcessor 예시

```java
@Bean
public CompositeItemProcessor<Customer, CustomerDto> compositeProcessor() {
    CompositeItemProcessor<Customer, CustomerDto> processor = new CompositeItemProcessor<>();
    processor.setDelegates(List.of(
        new ValidationProcessor(),    // 1단계: 검증
        new EnrichmentProcessor(),    // 2단계: 데이터 보완
        new TransformationProcessor() // 3단계: 변환
    ));
    return processor;
}
```

---

## 4. ItemWriter 구현체

```java
@FunctionalInterface
public interface ItemWriter<T> {
    void write(@NonNull Chunk<? extends T> chunk) throws Exception;
    // chunk 단위(commit-interval)로 호출됨
}
```

### 주요 구현체

| 구현체 | 대상 | 특징 |
|--------|------|------|
| `FlatFileItemWriter` | 파일 | LineAggregator, 기존 파일 덮어쓰기/append 설정 가능 |
| `StaxEventItemWriter` | XML 파일 | Marshaller 사용 |
| `JsonFileItemWriter` | JSON 파일 | ObjectMapper 사용 |
| `JdbcBatchItemWriter` | RDB | JDBC batch insert/update. 성능 우수 |
| `JpaItemWriter` | JPA | `EntityManager.merge()` 호출. N+1 주의 |
| `CompositeItemWriter` | 여러 대상 | 동일 아이템을 여러 Writer에 전달 |
| `ClassifierCompositeItemWriter` | 조건별 | 아이템 조건에 따라 다른 Writer 선택 |

### JdbcBatchItemWriter 예시

```java
@Bean
public JdbcBatchItemWriter<Customer> customerWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<Customer>()
        .dataSource(dataSource)
        .sql("INSERT INTO customer (id, name, email) VALUES (:id, :name, :email)")
        .beanMapped() // Customer 필드를 Named Parameter로 자동 매핑
        .assertUpdates(true) // 업데이트 건수 검증
        .build();
}
```

---

## 5. Skip과 Retry

### Skip (건너뛰기)

```java
@Bean
public Step tolerantStep(JobRepository jobRepository,
                         PlatformTransactionManager transactionManager) {
    return new StepBuilder("tolerantStep", jobRepository)
        .<Customer, Customer>chunk(10, transactionManager)
        .reader(reader())
        .writer(writer())
        .faultTolerant()
            .skip(DataIntegrityViolationException.class) // 이 예외 발생 시 스킵
            .skipLimit(100) // 최대 100건까지만 스킵 허용
            .noSkip(FatalException.class) // 이 예외는 스킵 불가 (즉시 실패)
        .build();
}
```

### Retry (재시도)

```java
.faultTolerant()
    .retry(TransientDataAccessException.class) // 일시적 오류 시 재시도
    .retryLimit(3) // 최대 3회 재시도
```

### Skip + Retry 조합 동작

```
아이템 처리 실패 시:
  1. Retry 가능한 예외? → 재시도 (retryLimit 이하)
  2. Retry 한도 초과? 또는 Skip 가능한 예외?
     → 현재 Chunk 롤백
     → 해당 Chunk를 한 건씩 재처리 (Single-item mode)
  3. 각 건에서 실패 시 skipLimit 이하 → Skip (SkipListener 호출)
  4. skipLimit 초과 → Step 실패
```

### SkipListener / RetryListener

```java
// SkipListener: 스킵 발생 시 로깅/알람
public class CustomerSkipListener implements SkipListener<Customer, Customer> {
    @Override
    public void onSkipInRead(Throwable t) {
        log.warn("읽기 중 스킵: {}", t.getMessage());
    }

    @Override
    public void onSkipInProcess(Customer item, Throwable t) {
        log.warn("처리 중 스킵 — item: {}, error: {}", item, t.getMessage());
    }

    @Override
    public void onSkipInWrite(Customer item, Throwable t) {
        log.warn("쓰기 중 스킵 — item: {}, error: {}", item, t.getMessage());
    }
}
```

---

## 6. ItemReader vs ItemProcessor vs ItemWriter 역할 비교

| 구분 | 호출 단위 | null 처리 | 트랜잭션 |
|------|-----------|-----------|----------|
| ItemReader | 1건씩 | null 반환 → Step 완료 | 읽기는 트랜잭션 외부 (커서) 또는 내부 (JPA) |
| ItemProcessor | 1건씩 | null 반환 → 해당 건 필터링 | 트랜잭션 내부 |
| ItemWriter | Chunk 단위 | - | 트랜잭션 내부. 커밋 단위 |

---

## Related Notes

- [[01-배치-아키텍처]] — Job, Step, JobRepository
- [[03-Job-Flow-확장]] — 병렬 처리, 파티셔닝
- [[Practice-Spring배치]] — 연습 문제
