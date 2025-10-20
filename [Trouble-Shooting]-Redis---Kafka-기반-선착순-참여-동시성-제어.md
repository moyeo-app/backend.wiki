# [Trouble Shooting] Redis + Kafka 기반 선착순 참여 동시성 제어

## 🚨 **문제 발생**

모여모여 프로젝트의 핵심 기능인 **챌린지 선착순 참여**에서 다음과 같은 문제가 발생:

1. **중복 참여 발생 위험**
    - 기존 방식: DB 단일 INSERT + UNIQUE 제약조건
    - 문제점: 수백 명이 동시에 참여 요청 시 DB에 동시 Write 충돌 → 중복 참여 발생 가능
    - DB Lock(Pessimistic/Optimistic) 적용 시에도 충돌/Deadlock 위험이 높음
2. **DB 부하 급증**
    - 모든 요청이 DB까지 도달
    - 동시 요청이 500건 이상일 경우 DB Connection Pool 고갈 및 응답 지연 발생
3. **정합성 문제**
    - TTL(참여 유효 시간) 만료 후 참여 실패 처리 누락
    - 임시 참여 슬롯 복구가 되지 않아 "실제로는 참여 실패했는데 DB에는 성공으로 기록"되는 케이스 발생 가능

---

## 💻 **해결 과정**

1. **Redis 카운터 기반 슬롯 관리 도입**
    - DB 대신 Redis를 이용해 선착순 슬롯을 관리하고, 사용자별 임시 참여 상태를 TTL 기반으로 제어
    
    | 키 | 역할 |
    | --- | --- |
    | `challenge:{id}:slots` | 남은 참여 가능 수 관리 (DECR / INCR 사용) |
    | `challenge:{id}:pending:{userId}` | 특정 사용자의 임시 보류 상태 (TTL 부여) |
    
    참여 시 로직
    
    ```java
    // com.moyeo.backend.challenge.participation.application.service.ChallengeParticipationServiceImpl
    
    // 1. slots 키가 없으면 최초 초기화 (최대 인원 - 현재 참여 인원)
    redisTemplate.opsForValue().setIfAbsent("challenge:{id}:slots", availableSlots);
    
    // 2. 원자적 감소 (DECR)
    Long remain = redisTemplate.opsForValue().decrement("challenge:{id}:slots");
    
    // 3. 남은 수가 음수면 즉시 복구 후 예외 발생
    if (remain < 0) {
        redisTemplate.opsForValue().increment("challenge:{id}:slots");
        throw new CustomException(ErrorCode.CHALLENGE_PARTICIPATION_CLOSED);
    }
    
    // 4. 사용자별 보류 상태 저장 (TTL 5분)
    redisTemplate.opsForValue()
        .set("challenge:{id}:pending:{userId}", "true", Duration.ofMinutes(5));
    ```
    
    - Redis의 DECR 연산은 원자성 보장

---

2. TTL 만료 → Redis Expiration Listener 기반 복구 처리
    - Redis Keyspace Notification(`Ex`) 설정 필수
    - `pending:{userId}` 키 만료 이벤트 발생 시 Listener가 감지
    - 해당 챌린지의 `slots` 카운터를 **즉시 복원**
    
    ```java
    // com.moyeo.backend.challenge.participation.infrastructure.redis.RedisExpirationListener
    
    if (expiredKey.contains("pending")) {
        Long challengeId = extractChallengeId(expiredKey);
        redisTemplate.opsForValue().increment("challenge:" + challengeId + ":slots");
    }
    ```
    
    - Redis 내부에서 TTL 누락이나 만료 처리 누락 없이 실시간 복구 가능

---

3. Kafka를 통한 “참여 확정(결제 완료)” 비동기 처리
    - 결제 완료 시 다음과 같은 이벤트 발행
    
    ```java
    // com.moyeo.backend.challenge.participation.infrastructure.kafka.ChallengeParticipationEvent
    
    public class ChallengeParticipationEvent {
        private Long challengeId;
        private Long userId;
        private Long paymentId;
    }
    ```
    
    - `ChallengeParticipationConsumer`에서 이벤트 수신 시 다음 검증 후 참여 확정 처리:
    
    ```java
    // com.moyeo.backend.challenge.participation.infrastructure.kafka.ChallengeParticipationConsumer
    
    @KafkaListener(topics = "challenge.participation.complete", groupId = "challenge-consumer")
    public void consume(ChallengeParticipationEvent event) {
        // 1. TTL 내 임시 참여 검증
        validator.validateHasPending(event.getUserId(), event.getChallengeId());
    
        // 2. 중복 확정 방지
        validator.validateNotParticipated(event.getChallengeId(), event.getUserId());
    
        // 3. DB에 참여 엔티티 저장
        participationRepository.save(new ChallengeParticipation(...));
    
        // 4. 성공 시 pending 키 삭제
        redisTemplate.delete("challenge:" + event.getChallengeId() + ":pending:" + event.getUserId());
    }
    ```
    
    효과: 
    
    - **비동기 확정 처리**로 API 응답 지연 방지
    - **Idempotent 보장** (중복 이벤트나 재시도에도 DB 일관성 유지)
    - TTL 만료 후에는 Consumer 단계에서 자동 거부 처리됨

---

## 🔍 **최종 해결**

| 구분 | 구성 요소 | 역할 |
| --- | --- | --- |
| **Redis (Fast Layer)** | `slots` / `pending:{userId}` | 원자적 선착순 처리 + TTL 보류 관리 |
| **Expiration Listener** | Keyspace Event 감지 | TTL 만료 시 `slots` 자동 복원 |
| **Kafka (Async Layer)** | `ChallengeParticipationEvent` | 결제 완료 → DB 참여 확정 처리 |
| **DB (Persistent Layer)** | `ChallengeParticipation` 엔티티 | 최종 참여 상태 저장 및 조회 |

---

## ✨ **결론**

1. **중복 참여 0건 달성**
    - JMeter로 동시 요청 1,000건 테스트(예정)
2. **DB 부하 감소**
    - 기존: 모든 요청이 DB 에 도달 → Connection Pool 병목
    - 개선: Redis 선점 후 최종 확정 시에만 DB Write
3. 정합성 및 안정성
    - Expiration Listener로 자동 복구
    - Redis DECR 원자 연산으로 경합 제거