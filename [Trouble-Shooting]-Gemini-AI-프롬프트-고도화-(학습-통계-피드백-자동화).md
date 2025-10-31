# [Trouble Shooting] Gemini AI 프롬프트 고도화 (학습 통계 피드백 자동화)

---

## 🚨 문제 발생

### 1️⃣ 현상 요약

- Gemini API를 통해 주간 학습 통계 기반 피드백을 생성하는 기능에서, AI 응답이 **중복 문장·장문**으로 채워지거나, **응답이 비어 있는 오류**가 다수 발생
- 응답이 자유 텍스트로 반환되어 프론트 파싱 불가능
- 일부 요청은 **토큰 초과(Token Limit Exceeded)** 로 응답 자체가 오지 않음

[아래 이미지 참고]

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/74ad7497-f83e-4896-957e-d1fb83e6bbc5" />

- “학습에 대한 예습을 하세요.” “학습에 대한 피드백을 가지세요.” 같은 문장이 수십 번 반복되고, 내용이 비정형적으로 길게 생성됨

---

### 2️⃣ 원인 분석

- **프롬프트 설계 문제**
  - 역할(Role) 지시가 없고, 단순한 문장 요청 형태로 구성
  - 사용자의 주간 학습 통계 데이터(`totalMinutes`, `activeDays` 등)가 반영되지 않음
- **출력 제어 없음**
  - JSON Schema나 길이 제한 미적용 → 장문/불안정 응답
- **예외 처리 미흡**
  - 응답이 없을 경우(`null` or token 초과) 그대로 DB 저장 시도 → NPE 발생

---

### 3️⃣ 고도화 전 코드

```java
// com.moyeo.backend.routine.infrastructure.client.AbstractAiClient

protected String settingPrompt(RoutineStat stat) {
    String prompt = """
        주어진 학습 데이터를 바탕으로 분석, 격려, 그리고 구체적인 다음 주 계획을 제공해야 합니다.
        주간 총 공부 시간: %s (분)
        하루 평균: %s (분)
        집중 요일: %s
        적게 공부한 요일: %s
        출석률 높은 요일: %s
 
        아래 JSON 스키마로만 출력하세요. 각 필드는 **간결**, **중복 금지**:
        - routineAnalysis
        - emotionalFeedback
        - nextWeekRoutine
        """.formatted(
                stat.getTotalMinutes(),
                stat.getAvgMinutes(),
                stat.getFocusDay(),
                stat.getLeastDay(),
                stat.getHighAttendanceDays().toString());

    return prompt;
}
```

> ❗️문제점
>
> - `prompt` 에 역할 부여 X
> - `maxTokens`, `responseSchema` 등 **출력 제약 없음**
> - Gemini 응답이 장문이면 **토큰 초과 → 응답 X (500)**

---

## 💻 해결 과정

### 1️⃣ 프롬프트 구조 개선

- **역할(Role)** + **지시사항(Instruction)** + **데이터 삽입(Stat)** 3단 구성

```java
// com.moyeo.backend.routine.infrastructure.client.AbstractAiClient

protected String settingPrompt(RoutineStat stat) {
    String prompt = """
        당신은 개인 학습 습관을 분석하고 동기를 부여하는 AI 코치입니다.
        주어진 학습 데이터를 바탕으로 분석, 격려, 그리고 구체적인 다음 주 계획을 제공해야 합니다.
        주간 총 공부 시간: %s (분)
        하루 평균: %s (분)
        집중 요일: %s
        적게 공부한 요일: %s
        출석률 높은 요일: %s
 
        아래 JSON 스키마로만 출력하세요. 각 필드는 **간결**, **중복 금지**:
        - routineAnalysis: 사실 요약만. 동일 문구 반복 금지.
        - emotionalFeedback: 격려 톤, 과장/나열/중복 금지.
        - nextWeekRoutine: 구체적 요일/목표 포함, 나열/중복 금지.
        """.formatted(
                stat.getTotalMinutes(),
                stat.getAvgMinutes(),
                stat.getFocusDay(),
                stat.getLeastDay(),
                stat.getHighAttendanceDays().toString());

    return prompt;
}
```

---

### 2️⃣ 요청 바디 및 출력 제한 추가

```java
// com.moyeo.backend.routine.infrastructure.client.GeminiClient

private ObjectNode buildRequestBody(String prompt) {
    // contents
    ArrayNode parts = objectMapper.createArrayNode()
            .add(objectMapper.createObjectNode().put("text", prompt));
    ObjectNode content = objectMapper.createObjectNode();
    content.put("role", "user");
    content.set("parts", parts);
    ArrayNode contents = objectMapper.createArrayNode().add(content);

    // responseSchema
    ObjectNode schema = objectMapper.createObjectNode();
    schema.put("type", "OBJECT");
    ObjectNode props = objectMapper.createObjectNode();
    ObjectNode stringType = objectMapper.createObjectNode()
            .put("type", "STRING")
            .put("maxLength", 300);
    props.set("routineAnalysis", stringType);
    props.set("emotionalFeedback", stringType);
    props.set("nextWeekRoutine", stringType);
    schema.set("properties", props);

    // thinkingConfig
    ObjectNode thinkingConfig = objectMapper.createObjectNode();
    thinkingConfig.put("thinkingBudget", 0);

    // generationConfig
    ObjectNode generationConfig = objectMapper.createObjectNode();
    generationConfig.put("responseMimeType", "application/json");
    generationConfig.set("responseSchema", schema);
    generationConfig.put("temperature", 0.2);
    generationConfig.put("topK", 1);
    generationConfig.put("topP", 0.6);
    generationConfig.put("maxOutputTokens", 1024);
    generationConfig.set("thinkingConfig", thinkingConfig);

    ObjectNode body = objectMapper.createObjectNode();
    body.set("contents", contents);
    body.set("generationConfig", generationConfig);
    return body;
}
```

> 💡 핵심 개선점
>
> - `generationConfig`에 `responseSchema` 추가 → **JSON 강제 출력**
> - 각 필드별 **길이 제한** 및 **필수 키 지정**
> - Gemini가 **JSON 구조를 위반하거나 토큰 초과 시 바로 예외 처리**

---

### 3️⃣ 응답 파싱 및 검증

```java
// com.moyeo.backend.routine.infrastructure.client.GeminiClient

public Report generateResponse(RoutineStat stat) {
    String URL = baseUrl + "/v1beta/models/" + model + ":generateContent";;
    HttpHeaders headers = settingHeader();
    headers.set("x-goog-api-key", apiKey);

    String prompt = settingPrompt(stat);
    ObjectNode body = buildRequestBody(prompt);

    HttpEntity<ObjectNode> entity = new HttpEntity<>(body, headers);

    try {
        ResponseEntity<String> response = restTemplate.postForEntity(
                URL,
                entity,
                String.class
        );
        if (response.getBody() == null) {
            log.error("Gemini 응답 비어있음");
            throw new CustomException(ErrorCode.AI_BAD_RESPONSE);
        }
        log.info("Gemini 전체 응답: {}", response.getBody());
        JsonNode node = objectMapper.readTree(response.getBody());
        

        String json = node.path("candidates")
                .path(0).path("content").path("parts")
                .path(0).path("text").asText();

        if (json == null || json.isBlank()) {
            log.error("Gemini 응답 candidates 비어있음");
            throw new CustomException(ErrorCode.AI_BAD_RESPONSE);
        }

        JsonNode root = objectMapper.readTree(json);
        if (root.path("routineAnalysis").isMissingNode()
                || root.path("emotionalFeedback").isMissingNode()
                || root.path("nextWeekRoutine").isMissingNode()) {
            throw new CustomException(ErrorCode.AI_BAD_RESPONSE);
        }
        return objectMapper.treeToValue(objectMapper.readTree(json), Report.class);

    } catch (HttpClientErrorException e) {
        log.error("Gemini API 요청 실패 : {}", e.getMessage());
        throw new CustomException(ErrorCode.AI_API_CALL_FAILED);
    } catch (Exception e) {
        log.error("Gemini API 응답 처리 실패 : {}", e.getMessage());
        throw new CustomException(ErrorCode.AI_API_CALL_FAILED);
    }
}

```

---

## 🔍 최종 해결

[해결 과정 반영 후]

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d142ee74-6a8c-4c99-9358-4357f35f1359" />

- **반복 문장 제거**, **JSON 구조화**, **출력 길이 제한**, **응답 검증**이 추가되어 토큰 낭비와 비정형 응답 문제 모두 해결
- `Report` 엔티티에 AI 응답(`routineAnalysis`, `emotionalFeedback`, `nextWeekRoutine`)이 그대로 저장
- 프론트에서는 JSON key 기준으로 바로 출력 가능

-> 요청 50건 테스트에서 모두 성공적으로 응답

---

## ✨ 결론

| 구분 | 고도화 전 | 고도화 후 |
| --- | --- | --- |
| 프롬프트 | 단순 텍스트 | 역할 + 지시 + 통계 기반 |
| 출력 형식 | 자유 텍스트 | **JSON 구조화** |
| 길이 제약 | 없음 | **300자 제한 + 토큰 제한(1024)** |
| 오류 처리 | NPE / 토큰 초과 미처리 | **CustomException (AI_FEEDBACK_FAILED)** |
| 사용자 체감 | 반복·장문·무의미 | **간결·맞춤형 피드백** |