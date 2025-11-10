# [Concern] Spring Batch 기반 챌린지 상태 전환 및 학습 통계 집계

## 💦 배경

서비스 내에서 다음과 같은 **정기적 대량 처리 작업 필요**

- 매일 0시 기준으로 챌린지/참여 상태 자동 전환
- 하루 단위 학습 기록(`ChallengeLog`) 집계 및 일요일 기준 주간 통계/리포트 생성

이 로직을 실시간 요청 트랜잭션에 포함할 경우, 대량 업데이트로 인한 **DB 부하**, **응답 지연**, **정합성 문제** 발생 우려

→  `Spring Batch` 도입해 반복적이고 시간 기반의 일괄 처리

---

## 🚨 문제 정의

1. **실시간 처리의 한계**
  - 챌린지 상태나 통계 데이터를 `Service` 계층에서 처리하려하면 API 지연 발생
2. **데이터 정합성 저하 위험**
  - 매일/매주 동일 시점 기준으로 일괄 계산해야 하지만,각 요청 시점마다 계산이 달라질 수 있음
3. **재처리 어려움**
  - 특정 날짜 데이터 재집계(예: 장애 복구, 백필)가 불가능
  - 트랜잭션 분리 없이 동일 서비스 내에서 수정 시, 운영 중단 리스크 증가

---

## ✨ 개선 목표

- 매일 0시 기준으로 **자동 상태 전환** 및 **일/주간 집계 작업** 수행
- **대량 데이터 처리**를 효율적으로 수행하며, 요청 트래픽과 격리
- `targetDate` 파라미터 기반으로 **재실행/백필 기능**
- 실행 로그 및 스케줄 관리로 **운영 가시성 확보**

---

## 🔆 대안 검토

| 방식 | 설명 | 장점 | 단점 |
| --- | --- | --- | --- |
| **Service 내부 Cron 처리** | `@Scheduled` 메서드에서 직접 서비스 호출 | 구현 간단 | 대량 처리 시 트랜잭션/재실행 제어 어려움 |
| ✅ **Spring Batch** | Job/Step/Tasklet 구조 배치 | 재실행/모니터링 용이, Step 분리 구조 명확 | 초기 설정 복잡 |

→ **Spring Batch + Scheduler 조합으로 결정**

- 처리 단위를 Step(Tasklet)으로 나누어 명확히 관리 가능
- `JobParameters`를 통해 특정 날짜 기준 재집계 가능

---

## 🍎 설계

### 1️⃣ 챌린지 및 참여 상태 전환 배치

- 상태 전환 전용 Job/Step 선언
- 공통 리스너로 시작/종료/소요시간 로깅

```java
// src/main/java/com/moyeo/backend/challenge/batch/ChallengeBatchConfig.java

@Configuration
@RequiredArgsConstructor
public class ChallengeBatchConfig {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager transactionManager;
    private final LoggingJobExecutionListener loggingJobExecutionListener;

    private final ChallengeStatusTransitionTasklet challengeStatusTransitionTasklet;
    private final ParticipationStatusTransitionTasklet participationStatusTransitionTasklet;

    /*
    * 챌린지 상태 전환 (RECRUITING -> INPROGRESS, INPROGRESS -> END)
     */
    @Bean
    public Step challengeStatusTransitionStep() {
        return new StepBuilder("challengeStatusTransitionStep", jobRepository)
                .tasklet(challengeStatusTransitionTasklet, transactionManager)
                .build();
    }

    /*
     * 챌린지 참여 상태 전환 (NULL -> INPROGRESS, INPROGRESS -> END)
     */
    @Bean
    public Step participationStatusTransitionStep() {
        return new StepBuilder("participationStatusTransitionStep", jobRepository)
                .tasklet(participationStatusTransitionTasklet, transactionManager)
                .build();
    }

    @Bean
    public Job statusTransitionJob() {
        return new JobBuilder("StatusTransitionJob", jobRepository)
                .incrementer(new RunIdIncrementer())
                .listener(loggingJobExecutionListener)
                .start(challengeStatusTransitionStep())
                .next(participationStatusTransitionStep())
                .build();
    }
}

```

**구조**

- `StatusTransitionJob`
  - `challengeStatusTransitionStep` → `challengeStatusTransitionTasklet`
  - `participationStatusTransitionStep` → `participationStatusTransitionTasklet`

**Tasklet 예시**

- `targetDate` 기준으로 상태 일괄 전환
- `@StepScope` 로 실행시점 파라미터 주입

```java
// src/main/java/com/moyeo/backend/challenge/batch/ChallengeStatusTransitionTasklet.java
@Component
@StepScope
@RequiredArgsConstructor
public class ChallengeStatusTransitionTasklet implements Tasklet {
    
    private final ChallengeService challengeService;

    @Value("#{jobParameters['targetDate']}")
    private String targetDate;

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        LocalDate date = LocalDate.parse(targetDate);
        challengeService.updateStatus(date);
        return RepeatStatus.FINISHED;
    }
}


// src/main/java/com/moyeo/backend/challenge/batch/ParticipationStatusTransitionTasklet
@Component
@StepScope
@RequiredArgsConstructor
public class ParticipationStatusTransitionTasklet implements Tasklet {

    private final ChallengeParticipationService participationService;

    @Value("#{jobParameters['targetDate']}")
    private String targetDate;

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        LocalDate date = LocalDate.parse(targetDate);
        participationService.updateStatus(date);
        return RepeatStatus.FINISHED;
    }
}
```

**Repository**

- QueyrDSL 2번의 `update` 로 `INPROGRESS` / `END` 전환
- `flush` / `clear` 로 1차 캐시 정리

```java
// src/main/java/com/moyeo/backend/challenge/basic/infrastructure/repository/CustomChallengeInfoRepositoryImpl.java

@Override
public void updateStatus(LocalDate date) {

    long toInProgress = jpaQueryFactory
            .update(challenge)
            .set(challenge.status, ChallengeStatus.INPROGRESS)
            .set(challenge.updatedAt, LocalDateTime.now(clock))
            .where(isDeletedFalse()
                    .and(challenge.status.in(ChallengeStatus.RECRUITING, ChallengeStatus.CLOSED))
                    .and(challenge.startDate.loe(date))
            )
            .execute();

    long toEnd = jpaQueryFactory
            .update(challenge)
            .set(challenge.status, ChallengeStatus.END)
            .set(challenge.updatedAt, LocalDateTime.now(clock))
            .where(isDeletedFalse()
                    .and(challenge.status.eq(ChallengeStatus.INPROGRESS))
                    .and(challenge.endDate.lt(date))
            )
            .execute();

    entityManager.flush();
    entityManager.clear();

    log.info("[Batch:Update] 챌린지 상태 업데이트 date = {}, toInProgress = {}, toEnd = {}",
            date, toInProgress, toEnd);
}
```

---

### 2️⃣ 학습 집계 및 주간 통계 배치

- 학습 집계 및 주간 통계 용 Job/Step 선언
- 공통 리스너로 시작/종료/소요시간 로깅

```java
// src/main/java/com/moyeo/backend/study/infrastructure/batch/StudyBatchConfig.java

@Configuration
@RequiredArgsConstructor
public class StudyBatchConfig {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager transactionManager;
    private final LoggingJobExecutionListener loggingJobExecutionListener;

    @Bean
    public Step aggregateStudyStep(StudyTasklet tasklet) {
        return new StepBuilder("aggregateStudyStep", jobRepository)
                .tasklet(tasklet, transactionManager)
                .build();
    }

    @Bean
    public Job studyCalendarJob(@Qualifier("aggregateStudyStep") Step aggregateStudyStep) {
        return new JobBuilder("studyCalendarJob", jobRepository)
                .incrementer(new RunIdIncrementer())
                .listener(loggingJobExecutionListener)
                .start(aggregateStudyStep)
                .build();
    }
}

```

**구조**

- `studyCalendarJob`
  - `aggregateStudyStep` → `StudyTasklet`

**Tasklet**

- 학습 집계 함수(`studyService.aggregate(date)`) 호출

```java
// src/main/java/com/moyeo/backend/study/infrastructure/batch/StudyTasklet.java

@Component
@StepScope
@RequiredArgsConstructor
public class StudyTasklet implements Tasklet {

    private final StudyService studyService;

    @Value("#{jobParameters['targetDate']}")
    private String targetDate;

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        LocalDate date = LocalDate.parse(targetDate);
        log.info("[Batch] 총 공부 시간/주간 학습 집계/루틴 리포트 업데이트 배치 시작 date = {}", date);
        studyService.aggregate(date);
        log.info("[Batch] 총 공부 시간/주간 학습 집계/루틴 리포트 업데이트 배치 완료 date = {}", date);
        return RepeatStatus.FINISHED;
    }
}
```

**Service 내부 흐름 (집계 및 업서트)**

- 일간 집계 업서트
- 일요일이면 주간 통계/리포트/주간 참여 상태까지 실행됨

```java
// src/main/java/com/moyeo/backend/study/application/service/StudyServiceImpl.java

@Override
@Transactional
public void aggregate(LocalDate date) {
    List<ChallengeLogDailyAggregateDto> list = logRepository.aggregateDailyByUser(date);
    log.info("총 공부 시간 집계 완료, date = {}", date);

    if (!list.isEmpty()) {
        studyCalendarRepository.upsertAll(list);
    } else {
        log.info("집계 데이터 없음, date = {}", date);
    }

    if (date.getDayOfWeek() == DayOfWeek.SUNDAY) {
        log.info("주간 학습 통계 처리 시도, weekEndDate = {}", date);
        routineService.upsertWeeklyStat(date);
        log.info("주간 챌린지 참여 상태 처리 시도, weekEndDate = {}", date);
        participationService.updateWeeklyStatus(date);
        log.info("루틴 리포트 생성 처리 시도, weekEndDate = {}", date);
        routineService.upsertWeeklyReport(date);
    }
}
```

**배치 업서트 예시**

- JDBC 배치 + `ON CCONFLICT DO UPDATE` 형태
- 버퍼링으로 네트워크 라운드트립 최소화

```java
// src/main/java/com/moyeo/backend/study/infrastructure/repository/StudyCalendarUpsertRepositoryImpl.java

private static final String SQL = """
        INSERT INTO study_calendar (
            id,
            user_id, date, total_minutes,
            created_at, created_by,
            updated_at, updated_by,
            is_deleted
        )
        VALUES (
            :id,
            :userId, :date, :totalMinutes,
            :now,    :actor,
            :now,    :actor,
            false
        )
        ON CONFLICT (user_id, date)
        DO UPDATE SET
            total_minutes = EXCLUDED.total_minutes,
            updated_at    = EXCLUDED.updated_at,
            updated_by    = EXCLUDED.updated_by,
            is_deleted    = false
        """;

@Override
public void upsertAll(List<ChallengeLogDailyAggregateDto> list) {
    final String actor = auditorAware.getCurrentAuditor().orElse("SYSTEM");
    final LocalDateTime now =  LocalDateTime.now(clock);

     List<SqlParameterSource> buffer = new ArrayList<>(BATCH_SIZE);

     for (ChallengeLogDailyAggregateDto c : list) {
         buffer.add(new MapSqlParameterSource()
                 .addValue("id", UUID.randomUUID())
                 .addValue("userId", c.userId())
                 .addValue("date", c.date())
                 .addValue("totalMinutes", c.totalMinutes())
                 .addValue("actor",  actor)
                 .addValue("now",    now));

         if (buffer.size() == BATCH_SIZE) {
             jdbcTemplate.batchUpdate(SQL, buffer.toArray(SqlParameterSource[]::new));
             buffer.clear();
         }
     }
    if (!buffer.isEmpty()) {
        jdbcTemplate.batchUpdate(SQL, buffer.toArray(SqlParameterSource[]::new));
    }
}

```

---

### 3️⃣ 공통 스케줄러

```java
// src/main/java/com/moyeo/backend/common/scheduler/CommonBatchScheduler.java

@Scheduled(cron = "0 3 0 * * *", zone = "Asia/Seoul")
public void runForStudy() throws Exception {
    LocalDate target = LocalDate.now(clock).minusDays(1);

    JobParameters jobParameters = new JobParametersBuilder()
            .addString("targetDate", target.toString())
            .addLong("ts", System.currentTimeMillis())
            .toJobParameters();

    run(studyCalendarJob, jobParameters, "총 공부 시간/주간 학습 집계/루틴 리포트/주간 참여 상태 업데이트");
}

@Scheduled(cron = "0 1 0 * * *", zone = "Asia/Seoul")
public void runChallengeStatusTransition() throws Exception {
    LocalDate target = LocalDate.now(clock);

    JobParameters jobParameters = new JobParametersBuilder()
            .addString("targetDate", target.toString())
            .addLong("ts", System.currentTimeMillis())
            .toJobParameters();

    run(statusTransitionJob, jobParameters, "챌린지 상태 전환");
}

private void run(Job job, JobParameters params, String logTitle) {
    try {
        jobLauncher.run(job, params);
        log.info("[Batch] {} 스케줄러 작동 params={}", logTitle, params);
    } catch (Exception e) {
        log.error("[Batch] {} 스케줄러 실패 params={}", logTitle, params, e);
    }
}
```

> 매일 00:01 → 챌린지/참여 상태 전환
>
>
> 매일 00:03 → 학습 집계 및 주간 통계
>

---

### 4️⃣ 동작 흐름 요약

**상태 전환(매일 00:01)**

1. `CommonBatchScheduler.runChallengeStatusTransition()`가 `targetDate=today`로 `StatusTransitionJob` 실행
2. **Step1**
   `challengeStatusTransitionTasklet` → `ChallengeService.updateStatus(targetDate)`
  - `startDate ≤ targetDate`인 모집·마감 챌린지 → `INPROGRESS`
  - `endDate < targetDate`인 진행중 챌린지 → `END`
3. **Step2**
   `participationStatusTransitionTasklet` → 참여 엔티티 상태도 동일 기준 일괄 전환
4. `LoggingJobExecutionListener`로 **성공/실패·소요시간** 기록

학습 집계(매일 00:03, `targetDate=어제`)

1. `CommonBatchScheduler.runForStudy()`가 `studyCalendarJob` 실행 (`targetDate=yesterday`)
2. `StudyTasklet.execute` → `StudyService.aggregate(targetDate)`
3. `ChallengeLog`에서 **사용자×일자 집계** → `StudyCalendar` **업서트(batch)**
4. **만약** `targetDate`가 **일요일**이라면:
  - `RoutineStat` **주간 통계 업서트**
  - `Participation` **주간 실패(Failed) 마킹**(요구일수 대비 활동일 미달)
  - `RoutineReport` **주간 리포트 업서트**(요약/인사이트 저장)
5. `LoggingJobExecutionListener`로 실행 결과 로깅

---

## 💭 기대 효과

1. **대량 데이터 일괄 처리 안정화**
  - 트랜잭션 분리로 실시간 API 부하와 독립적 운영 가능
2. **정합성 보장**
  - 날짜 파라미터 기반으로 동일 기준 데이터 집계
3. **운영 효율성 향상**
  - 특정 날짜 재실행(`targetDate` 파라미터 조정)으로 장애 복구 용이
4. **DB 부하 감소**
  - `batchUpdate`, `ON CONFLICT DO UPDATE`로 네트워크 라운드트립 최소화

---

## ⚡️ 기존 방식과 비교

| 구분 | 기존 방식 | 개선 후(Spring Batch) |
| --- | --- | --- |
| 실행 시점 | 요청 시 실시간 처리 | 스케줄 기반(매일 00시) |
| 트랜잭션 | 서비스 계층 내 수행 | 배치 Job 단위 트랜잭션 |
| 재처리 | 불가능 | `targetDate` 기반 재실행 가능 |
| 성능 | 요청 지연 및 DB 부하 | 별도 Job 격리로 부하 감소 |
| 구조 | 로직 혼합 | Job / Step / Tasklet 분리로 명확 |

---

## ✏️ 향후 계획

1. **Batch Job Repository 기반 실행 이력 대시보드 추가**
  - `JobExecution` 상태를 Prometheus/Grafana에 노출
2. **운영 재실행 CLI / Admin API 제공**
  - `targetDate` 입력으로 과거 데이터 백필
3. **Job 중복 실행 방지 로직 추가**
  - `JobRepository` 상태 기반 Lock 처리