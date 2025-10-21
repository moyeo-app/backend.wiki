# [Concern] OAuth2 로그인 리팩토링

## 💦 **배경**

- 초기 구현은 **카카오/구글 OAuth2 로그인 로직**을 각기 별도로 작성하여,
    
    `RestTemplate` 호출·파라미터 구성·헤더 세팅·예외 처리·응답 DTO 파싱이 **Provider별 복붙 구조**로 존재
    
- 각 Provider의 API 흐름은 동일(토큰 교환 → 사용자 정보 조회 → 사용자 매핑)이지만,
    
    **중복 코드가 많고 관리 포인트가 늘어** 유지보수성이 떨어짐
    
- 특히 신규 Provider(네이버, 애플 등) 추가 시 Controller, Service, Config 등 여러 계층 수정이 필요했음
- 예외 처리나 설정 관리도 Provider별로 산재되어 **일관성 부족** 문제가 존재

---

## 🚨 **문제 정의**

1. **중복 코드**
    - Kakao와 Google 로직이 거의 동일하나, 각 클래스별로 동일 패턴의 HTTP 요청/응답 처리 중복
2. **확장성 저하**
    - 신규 Provider 추가 시 Controller, Service, Config 수정 불가피
3. **테스트 어려움**
    - 외부 API 의존이 강해 단위 테스트 격리 불가
4. **예외 일관성 부족**
    - 각 Provider마다 응답 형태가 달라 일관된 에러 핸들링이 어려움
5. **설정 분산**
    - `client_id`, `client_secret`, `token_uri`, `user_info_uri` 등이 클래스별로 분산 관리

---

## ✨ **개선 목표**

- **전략(Strategy) + 팩토리(Factory) 패턴 적용**
    
    → Provider별 구현을 모듈화하고, 공통 인터페이스로 접근
    
- **공통 추상 클래스**(`AbstractOAuthProviderService`) 도입
    
    → HTTP 요청/응답 로직, 공통 파라미터, 헤더 생성, 예외 처리 통합
    
- **Provider 설정 외부화**
    
    → `OAuthProviderConfigProperties` 로 `application.yml`에 통합 관리
    
- **테스트 용이성 확보**
    
    → `RestTemplate` 주입 구조로 단위 테스트(MockRestServiceServer) 가능
    
- **공통 사용자 모델 정규화**
    
    → `OAuthUserInfo` 인터페이스로 Kakao/Google 사용자 정보 구조 통일
    

---

## 🔆 **대안 검토**

| 대안 | 설명 | 장단점 |
| --- | --- | --- |
| ① 기존 유지 (복붙 최소화 수준) | 동일 로직 반복, 임시 수습 수준 | ✅ 빠른 수정❌ 중복/확장성 문제 지속 |
| ② Spring Security OAuth2 Client 도입 | 필터 기반 자동화 로그인 | ✅ 표준화 용이❌ 세밀 제어 어려움, 커스텀 도메인 매핑 복잡 |
| ③ **경량 커스텀 구조 + 전략/팩토리 패턴 (채택)** | 기존 REST 구조 유지하며 구조 개선 | ✅ 확장성·테스트성↑, 유지보수 용이❌ Bean 주입/테스트 구성 필요 |

➡ **결론:**

③번 채택 — 기존 로직을 유지하면서 구조적 중복 제거, 확장성 및 테스트 용이성 확보

---

## 🍎 **설계**

### 1️⃣ 패키지 구조

```
com.moyeo.backend.auth
 ├─ application
 │   └─ service/
 │       └─ AuthServiceImpl.java              // 로그인/콜백 진입점
 ├─ infrastructure
 │   ├─ client/
 │   │   ├─ OAuthProviderService.java         // 전략 인터페이스
 │   │   ├─ AbstractOAuthProviderService.java // 공통 추상 클래스 (공통 HTTP 로직)
 │   │   ├─ KakaoAuthService.java             // 카카오 어댑터
 │   │   └─ GoogleAuthService.java            // 구글 어댑터
 │   ├─ factory/
 │   │   └─ OAuthProviderFactory.java         // Provider 라우팅 팩토리
 │   └─ config/
 │       └─ OAuthProviderConfigProperties.java // @ConfigurationProperties
 ├─ domain/
 │   └─ OAuthUserInfo.java                    // 공통 사용자 정보 인터페이스
 └─ presentation/
     └─ controller/AuthController.java        // /api/auth/{provider}/login, /callback

```

---

### 2️⃣ 주요 클래스 역할

### 🧩 `OAuthProviderService` (전략 인터페이스)

```java
public interface OAuthProviderService {
    TokenResponse getAccessToken(String authorizationCode);
    OAuthUserInfo getUserInfo(String accessToken);
}

```

### 🧱 `AbstractOAuthProviderService` (공통 추상 클래스)

- 각 Provider 공통 로직을 캡슐화 (HTTP 요청, 파라미터 세팅, 예외 처리)

```java
protected MultiValueMap<String, String> settingParams(String authorizationCode) { ... }
protected ResponseEntity<TokenResponse> requestToken(MultiValueMap<String, String> params) { ... }
protected HttpHeaders settingAuthHeader(String accessToken) { ... }
protected <T> ResponseEntity<T> requestUserInfo(HttpHeaders headers, Class<T> responseType) { ... }

```

### 🧩 `KakaoAuthService` / `GoogleAuthService`

- Provider별 실제 API 엔드포인트와 DTO 바인딩 담당
- `@Service("kakao")`, `@Service("google")` 로 등록
- `AbstractOAuthProviderService` 상속받아 API 차이만 구현

```java
@Override
public TokenResponse getAccessToken(String authorizationCode) {
    MultiValueMap<String, String> params = settingParams(authorizationCode);
    if (config.getClientSecret() != null) {
        params.add("client_secret", config.getClientSecret());
    }
    return requestToken(params).getBody();
}

```

### ⚙️ `OAuthProviderFactory`

- Provider 이름(kakao/google)에 맞는 Bean을 주입받아 반환

```java
@Component
@RequiredArgsConstructor
public class OAuthProviderFactory {
    private final Map<String, OAuthProviderService> serviceMap;

    public OAuthProviderService getProvider(String provider) {
        return serviceMap.get(provider); // (추후 미등록시 예외화 예정)
    }
}

```

### 🧩 `OAuthProviderConfigProperties`

- `application.yml` 내 Provider별 속성 외부화

```yaml
oauth:
  providers:
    kakao:
      client-id: ${KAKAO_CLIENT_ID}
      client-secret: ${KAKAO_CLIENT_SECRET}
      token-uri: https://kauth.kakao.com/oauth/token
      user-info-uri: https://kapi.kakao.com/v2/user/me
    google:
      client-id: ${GOOGLE_CLIENT_ID}
      client-secret: ${GOOGLE_CLIENT_SECRET}
      token-uri: https://oauth2.googleapis.com/token
      user-info-uri: https://openidconnect.googleapis.com/v1/userinfo

```

### 🧩 `AuthServiceImpl`

- `OAuthProviderFactory`를 통해 Provider별 서비스를 동적으로 호출
- 두 가지 플로우를 모두 지원:
    - `/api/auth/{provider}/callback`: authorization code 교환 플로우
    - `/api/auth/{provider}/login`: access_token 직접 전달 플로우

```java
OAuthProviderService service = factory.getProvider(provider);
OAuthUserInfo userInfo = service.getUserInfo(accessToken);
```

---

## 💭 **기대 효과**

| 항목 | 개선 전 | 개선 후 |
| --- | --- | --- |
| 코드 중복 | 각 Provider마다 RestTemplate 로직 반복 | 추상 클래스 공통화로 중복 제거 |
| 확장성 | Controller/Service/Config 수정 필요 | Provider별 Service 1개만 추가 |
| 테스트 | 통합 테스트 위주 | 단위 테스트(MockRestServiceServer) 가능 |
| 예외 처리 | Provider별 상이 | 표준 CustomException 구조로 통합 |
| 설정 관리 | 코드에 하드코딩 | `application.yml` 외부화 |

---

## ⚡️ **기존 방식과 비교**

| 구분 | 기존 (Provider별 독립 로직) | 개선 (전략 + 팩토리 구조) |
| --- | --- | --- |
| 구조 | KakaoAuthService, GoogleAuthService 완전 별도 | 공통 추상 클래스 + 전략 인터페이스 상속 |
| 확장성 | Provider 추가 시 Controller/Service 수정 필요 | Service Bean만 추가 |
| 테스트 | 통합테스트 의존 | MockRestServiceServer로 단위 테스트 |
| 예외 처리 | 불일관 | CustomException + ErrorCode 통일 |
| 설정 관리 | 코드 상수로 관리 | ConfigProperties로 외부화 |

---

## ✏️ **향후 계획**

1. **Factory 미등록 Provider 예외화**
    
    → `OAUTH_UNSUPPORTED_PROVIDER` 코드 추가 예정
    
2. **RestTemplate Bean 주입 일원화**
    
    → `AbstractOAuthProviderService` 내부 `new RestTemplate()` 제거
    
3. **어댑터 단위 테스트 추가(MockRestServiceServer)**
    
    → Kakao/Google API 응답 모킹으로 단위 검증
    
4. **client_secret 옵션화(Kakao)**
    
    → 설정에 따라 조건부 파라미터 추가
    
5. **PKCE + code 기반 로그인 플로우 중심화**
    
    → access_token 직접 로그인은 단계적 폐지
    
6. **Resilience4j 연동**
    
    → 외부 API 장애 시 서킷브레이커/리트라이 적용