# [Concern] DB 인덱스 튜닝
## 💦 배경

- “특정 날짜에 **참여 중인 챌린지 목록**”을 자주 조회(메인 페이지)
- **기존 쿼리**:

    ```sql
    ... WHERE p.user_id=:u AND p.is_deleted=false
      AND :d BETWEEN i.start_date AND i.end_date AND i.is_deleted=false
    ORDER BY p.created_at DESC
    LIMIT :pageSize OFFSET :off;
    ```

- 사용자 필터(`p.user_id`), 삭제 플래그, 정렬(`p.created_at DESC`)까지 겹치며 **선택도 저하** 및 **B-Tree 제약** 노출

## 🚨 문제 정의

1. `start_date`/`end_date` **양방향 범위**로 B-Tree가 일관되게 잘 먹히지 않음
2. “기간 포함” 패턴이 여러 API에서 반복되어 **스캔 범위 증가**
3. 정렬/필터와의 조합을 고려한 **복합 인덱스 설계 난이도 상승**

## ✨ 개선 목표

- “**기준일이 기간에 포함**되는가?”를 **단일 연산**으로 판정
- 사용자 필터/정렬과 **공존 가능한 인덱스 구성**(조인 포함)

## 🔆 **대안 검토**

1. **B-Tree 복합 인덱스**(예: `(start_date, end_date)`, `(user_id, start_date)`)
    - 장점: 간단, 범용.
    - 단점: 양방향 범위 조건에서 계획 품질이 불안정, 조합이 늘수록 관리 난이도 급증.
2. **함수 인덱스**(예: `start_date <= :d`·`end_date >= :d`를 함수로 래핑)
    - 장점: 특정 패턴 최적화 가능.
    - 단점: 유지보수 복잡, 조합 조건 커버에 한계.
3. **Range 타입(daterange) + GiST/Sp-GiST 인덱스 (채택)**
    - 장점: Postgres에서 “구간 포함/중첩” 계열을 **1연산**으로 최적화(`@>`·`&&`).
    - 단점: 스키마 변경 필요(컬럼 추가), 범위 경계 규칙(포함/미포함) 결정 필요.

➡ **결론**: 3번 채택 — **`daterange` + GiST**로 기간 포함 쿼리를 표준화.

## 🍎 설계

### (1) 스키마/인덱스

- 컬럼 추가: `period`

```sql
-- 참여: 사용자/정렬 + 부분 인덱스
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_cp_user_created_live
    ON challenge_participation (user_id, created_at DESC)
    WHERE is_deleted = false;

-- 챌린지: 기간 컬럼 + GiST (부분 인덱스 아님)
ALTER TABLE challenge_info
    ADD COLUMN IF NOT EXISTS period daterange
    GENERATED ALWAYS AS (daterange(start_date, end_date, '[]')) STORED;

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_chal_period_gist
    ON challenge_info USING gist (period);
```

> []는 양끝 포함으로, 기존 BETWEEN 의미와 동일.
>

### (2) 조회 쿼리 (메인페이지용)

- **Before**

    ```sql
    SELECT *
    FROM challenge_participation p
    JOIN challenge_info i ON p.challenge_id = i.id
    WHERE p.user_id=:u AND p.is_deleted=false
      AND :d BETWEEN i.start_date AND i.end_date AND i.is_deleted=false
    ORDER BY p.created_at DESC
    LIMIT :pageSize OFFSET :off;
    ```

- **After**

    ```sql
    SELECT p.*
    FROM challenge_participation p
    JOIN challenge_info i ON p.challenge_id = i.id
    WHERE p.user_id=:u AND p.is_deleted=false
      AND i.period @> :d::date AND i.is_deleted=false
    ORDER BY p.created_at DESC
    LIMIT :pageSize OFFSET :off;
    ```


## 📏 측정/검증 절차

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
-- 재가동 필요

SELECT pg_stat_statements_reset();

-- BEFORE: 베이스라인 측정
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT *
FROM challenge_participation p
         JOIN challenge_info i ON p.challenge_id = i.id
WHERE p.user_id=:u AND p.is_deleted=false
  AND :d BETWEEN i.start_date AND i.end_date AND i.is_deleted=false
ORDER BY p.created_at DESC
    LIMIT :pageSize OFFSET :off;

-- BEFORE: 스냅샷
CREATE TEMP TABLE snap_before AS
SELECT SUM(calls) calls,
       ROUND((SUM(total_exec_time)/NULLIF(SUM(calls),0))::numeric, 3) mean_ms,
       ROUND(SUM(total_exec_time)::numeric, 3) total_ms
FROM pg_stat_statements
WHERE query ILIKE '%FROM challenge_participation%'
  AND query ILIKE '%JOIN challenge_info%'
  AND query ILIKE '%BETWEEN%';

SELECT pg_stat_statements_reset();

-- 인덱스 적용 + ANALYZE

-- AFTER: 베이스라인 측정
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT p.*
FROM challenge_participation p
         JOIN challenge_info i ON p.challenge_id = i.id
WHERE p.user_id = '7539c2e1-9e40-4d3d-92f1-72a1debeb602' AND p.is_deleted = false
  AND i.period @> CAST('2025-09-19' AS date) AND i.is_deleted = false
ORDER BY p.created_at DESC
LIMIT 3 OFFSET 0;

-- AFTER: 스냅샷
CREATE TEMP TABLE snap_after AS
SELECT SUM(calls) calls,
       ROUND((SUM(total_exec_time)/NULLIF(SUM(calls),0))::numeric, 3) mean_ms,
       ROUND(SUM(total_exec_time)::numeric, 3) total_ms
FROM pg_stat_statements
WHERE query ILIKE '%FROM challenge_participation%'
  AND query ILIKE '%JOIN challenge_info%'
  AND ( query ILIKE '%period @>%' OR query ILIKE '%daterange(% @>%' );

-- 단일 쿼리 식별자 집계 비교 (예: 6586042529676127629)
SELECT queryid,
       SUM(calls) calls,
       ROUND((SUM(total_exec_time)/NULLIF(SUM(calls),0))::numeric,2) mean_ms,
       ROUND(SUM(total_exec_time)::numeric,2) total_ms
FROM pg_stat_statements
WHERE queryid = 6586042529676127629
GROUP BY queryid;

RESET enable_seqscan;
```

## 📈 결과

| Before | After |
| --- | --- |
| <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/3373e420-340b-46b9-ae71-ff1a2cdb8fea" /> | <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/9a4fa6d1-16c3-4e6e-b3d3-de3abcef5931" /> |

집계 결과

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/23b94163-6a6a-4d8d-af29-8da072971783" />

| 구분 | Plan Summary | 주요 Scan | 실행시간(ms) |
| --- | --- | --- | --- |
| Before | Seq Scan + Sort | `Seq Scan on p`, `Seq Scan on i` | 0.238 |
| After | Nested Loop + Index Scan | `GiST(period)`, `idx_cp_user_created_live` | 0.132 |

## 💭 기대 효과

1. “기간 포함” 판정의 **단일 연산화**(`@>`)로 계획 안정성 개선
2. 참여 테이블 **부분 인덱스**로 불필요한 힙 접근 감소
3. 조합 최적화: `p.user_id` + `p.created_at DESC`와 공존
4. 운영 단순화: 생성 칼럼 기반으로 애플리케이션 변경 최소화

## ⚡️ 기존 대비

| 항목 | Before | After | 개선 포인트 |
| --- | --- | --- | --- |
| 기간 판정 | `BETWEEN start_date AND end_date` | `period @> :date` | daterange 연산으로 단일 비교 |
| 인덱스 사용 | ❌ Seq Scan | ✅ GiST + B-Tree | 양쪽 테이블 모두 인덱스 활용 |
| 정렬 | Sort (CPU 정렬) | Index 정렬 커버 | 정렬 비용 제거 |
| 평균 실행시간 | 0.238 ms | 0.132 ms | −44.5% 개선 |
| Scan 방식 | Seq Scan 2개 | Index Scan 2개 | 접근 범위 최소화 |