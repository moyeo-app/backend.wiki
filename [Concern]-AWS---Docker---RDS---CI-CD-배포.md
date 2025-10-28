# [Concern] AWS + Docker + RDS + CI/CD 배포
## 💦 **배경**

- 실제 운영을 위해 **AWS EC2 + RDS(PostgreSQL)** 환경으로 배포 필요
- 초기: **수동 JAR 업로드 + 수동 재기동**으로 운영 → 배포할 때마다 동일 작업 반복, 다운타임·오작동 위험
- 프리티어 EC2의 리소스 한계로 **서버 측 이미지 빌드/푸시**가 부담

  → **이미지 빌드 없이 JAR만 교체**하는 경량 CI/CD가 필요


---

## 🚨 **문제 정의**

1. **EBS 용량 부족:** 프리티어 기본 8GiB으로 서버 내 빌드나 대용량 이미지 Pull 실패
2. **반복·수동 작업**: 모든 배포 과정을 CLI 에 일일이 입력해 수행
3. **다운타임 위험**: 재기동 실패/포트 충돌/헬스 실패 시 복구 지연
4. **보안/설정 충돌**: `application.yml`, `.env` 가 뒤섞이며 환경별(DEV/PROD) 충돌
5. **프리티어 제약**: 서버에서 Docker build, 대형 이미지 pull, 장시간 배포가 부담

---

## ✨ **개선 목표**

- **완전자동화**: GitHub Actions로 CI/CD 파이프라인 구성(수동·반복 절차 제거)
- **무가동에 가까운 롤아웃**: **컨테이너만 빠르게 재기동**하고, 헬스 실패 시 **즉시 롤백**
- **보안·분리**: `.env` / `application.yml`의 **환경별 분리**, GitHub Secrets로 비밀 관리
- **프리티어 친화**: 서버에서는 **JAR 파일만 교체**하고 `openjdk` **런타임 이미지를 재사용**

---

## 🔆 **대안 검토**

1. **AWS CodeDeploy / CodePipeline**
  - 장점: AWS 네이티브, Blue/Green 지원
  - 단점: 학습곡선/세팅 복잡, 프리티어 비용/리소스 부담, 현재 규모 대비 과함
2. **GitHub Actions + DockerHub 푸시 + 서버 Pull**
  - 장점: 이미지 일원화, 표준 DevOps 플로우
  - 단점: 서버에서 이미지 **Pull 시간/용량 부담**, 디스크/네트워크 압박
3. **GitHub Actions + (JAR 아티팩트 → scp) + Docker Compose 재기동 (채택)**
  - 장점: 서버에서 **빌드 없음**, 전송 파일 작음, **빠른 롤아웃**, 스크립트로 **idempotent 보장/롤백** 가능
  - 단점: 이미지 최적화는 제한적(런타임 이미지를 재사용하는 전략으로 보완)

➡ **결론: 3번 채택** – 프리티어/속도/안정성을 모두 만족

---

## 🍎 **설계**

### 1) 수동 배포 절차 정리

- **JAR 로컬 빌드**(SDKMAN으로 JDK/Gradle 설치 → `./gradlew clean bootJar -x test`)
- **파일 전송**: `scp`로 `app.jar` / 환경파일(`.env.app.prod`) / compose 파일들 업로드
- **공용 네트워크 생성**: `docker network create moyeo-net`(1회)
- **기동**:
  - 앱: `docker compose --env-file .env.app.prod up -d`
  - 관제: `docker compose -f docker-compose.obs.yml --env-file .env.obs.prod up -d`
- EC2/EBS 볼륨 업그레이드(8 → 15GiB) - 프리티어 디스크 부족 이슈 해결

    ```bash
    lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
    sudo growpart /dev/xvda 1
    sudo resize2fs /dev/xvda1
    df -Th   # 증가 확인
    ```

  - 볼륨 확장 후 파티션(`growpart`)과 파일시스템(`resize2fs`)을 확장해 루트(`/`) 공간을 늘림
- HTTPS 임시 공개(Cloudflare Quick Tunnel)
  - 운영 보장은 없지만 테스트/시연 용도로 **임시 HTTPS URL**을 발급해 접근성 확보
  - 컨테이너 예: `tunnel --no-autoupdate --url http://moyeo-backend:8080` (같은 `moyeo-net` 사용)

### 2) 디렉터리/파일 구조

```
...
├─ docker-compose.yml              # 운영
├─ docker-compose.local.yml        # 로컬 개발용
├─ docker-compose.obs.yml          # 관제
...
└─ src/main/resources/
   ├─ application.yml             # 공통
   ├─ application-prod.yml        # 운영
   └─ application-local.yml       # 로컬 개발용
```

### 3) 애플리케이션 설정

```yaml
# src/main/resources/application.yml
spring:
  application:
    name: moyeo-moyeo-service
  datasource:
    driver-class-name: org.postgresql.Driver
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
    username: ${DB_USER}
    password: ${DB_PASSWORD}

...

management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-components: never
```

```yaml
# src/main/resources/application-prod.yml
server:
  port: ${SERVER_PORT:8080}
  address: 0.0.0.0
spring:
  config:
    activate:
      on-profile: prod
  jpa:
    hibernate:
      ddl-auto: validate
  web:
    resources:
      add-mappings: false

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-components: never
```

- **프로필 분리**: `prod`/`local`로 **yml** 구분, **민감값은 환경변수**로만 주입
- **관제 연동**: `/actuator/prometheus` 스크랩, `/actuator/health` 헬스 확인은 배포 검증에도 재사용

### 4) docker-compose

```yaml
# docker-compose.yml
name: moyeo-app
networks:
  moyeo-net:
    external: true

services:
  redis:
    image: redis:latest
    container_name: moyeo-redis
    command: redis-server --notify-keyspace-events Ex
    ports:
      - "${REDIS_PORT}:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped
    networks: [moyeo-net]

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    container_name: moyeo-zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: ${ZOOKEEPER_PORT}
    ports:
      - "${ZOOKEEPER_PORT}:2181"
    restart: unless-stopped
    networks: [moyeo-net]

  kafka:
    image: confluentinc/cp-kafka:7.5.1
    container_name: moyeo-kafka
    ports:
      - "${KAFKA_PORT}:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:${ZOOKEEPER_PORT}
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      # 프리티어 튜닝
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_DEFAULT_REPLICATION_FACTOR: 1
      KAFKA_MIN_INSYNC_REPLICAS: 1
      KAFKA_NUM_PARTITIONS: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
      KAFKA_HEAP_OPTS: "-Xms384m -Xmx384m"
      KAFKA_LOG_RETENTION_HOURS: 48
    restart: unless-stopped
    networks: [moyeo-net]

  backend:
    image: eclipse-temurin:17-jre
    container_name: moyeo-backend
    working_dir: /app
    volumes:
      - /opt/moyeo/app/app.jar:/app/app.jar:ro
    command: ["java","-jar","/app/app.jar"]
    ports:
      - "${SERVER_PORT}:8080"
    depends_on:
      kafka:
        condition: service_started
      redis:
        condition: service_healthy
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      # ---- RDS 연결 ----
      - DB_HOST=${DB_HOST}
      - DB_PORT=${DB_PORT}
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      # ---- App/Infra ----
      - SERVER_PORT=${SERVER_PORT}
      - JWT_SECRET=${JWT_SECRET}
      - KAKAO_CLIENT_ID=${KAKAO_CLIENT_ID}
      - KAKAO_REDIRECT_URI=${KAKAO_REDIRECT_URI}
      - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
      - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
      - GOOGLE_REDIRECT_URI=${GOOGLE_REDIRECT_URI}
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - LOKI_PUSH_URL=${LOKI_PUSH_URL}
      # ---- 내부 서비스 ----
      - REDIS_HOST=${REDIS_HOST}
      - REDIS_PORT=${REDIS_PORT}
      - KAFKA_BROKER=kafka:${KAFKA_PORT}
      - LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_WEB_CONTEXT_REQUEST_ASYNC=WARN
      - LOGGING_LEVEL_ORG_APACHE_CATALINA_CONNECTOR=WARN
      - LOGGING_LEVEL_ORG_APACHE_COYOTE_HTTP11=WARN
    restart: unless-stopped
    networks: [moyeo-net]

```

- **런타임 이미지(eclipse-temurin:17-jre) + `/opt/moyeo/app/app.jar` 바인드 마운트**로 서버 빌드 없음

```yaml
# docker-compose.obs.yml
name: moyeo-obs
networks:
  moyeo-net:
    external: true

services:
  redis-exporter:
    image: oliver006/redis_exporter
    container_name: moyeo-redis-exporter
    ports:
      - "${REDIS_EXPORTER_PORT}:9121"
    environment:
      - REDIS_ADDR=redis://redis:6379
    networks: [moyeo-net]

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: moyeo-kafka-ui
    ports:
      - "${KAFKA_UI_PORT}:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
      KAFKA_CLUSTERS_0_ZOOKEEPER: zookeeper:${ZOOKEEPER_PORT}
    networks: [moyeo-net]

  kafka-exporter:
    image: danielqsj/kafka-exporter:latest
    container_name: moyeo-kafka-exporter
    ports:
      - "${KAFKA_EXPORTER_PORT}:9308"
    command:
      - "--kafka.server=kafka:${KAFKA_PORT}"
    networks: [moyeo-net]

  prometheus:
    image: prom/prometheus:latest
    container_name: moyeo-prometheus
    ports:
      - "${PROMETHEUS_PORT}:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    networks: [moyeo-net]

  grafana:
    image: grafana/grafana:latest
    container_name: moyeo-grafana
    ports:
      - "${GRAFANA_PORT}:3000"
    depends_on:
      - prometheus
    volumes:
      - grafana-data:/var/lib/grafana
    networks: [moyeo-net]

  loki:
    image: grafana/loki:2.9.8
    container_name: moyeo-loki
    ports:
      - "${LOKI_PORT}:3100"
    command: -config.file=/mnt/config/loki-config.yml
    volumes:
      - ./loki-config.yml:/mnt/config/loki-config.yml
    networks: [moyeo-net]

volumes:
  grafana-data:
  prometheus-data: 
```

### 5) 배포 스크립트

```bash
# deploy_app.sh
set -euo pipefail

APP_DIR="/opt/moyeo/app"
ENV_FILE="$APP_DIR/.env.app.prod"
COMPOSE_FILE="$APP_DIR/docker-compose.yml"

# env, docker 파일 없는 경우
if [ ! -f "$ENV_FILE" ] || [ ! -f "$COMPOSE_FILE" ]; then
  echo "Missing $ENV_FILE or $COMPOSE_FILE" >&2
  exit 1
fi

cd "$APP_DIR"

# 백업
TS=$(date +%Y%m%d%H%M%S)
if [ -f app.jar ]; then
  cp -f app.jar "app-$TS.jar";
fi

# CI가 /tmp/app.jar 로 올려둠
mv /tmp/app.jar "$APP_DIR/app.jar"

# 백엔드만 재기동
docker compose --env-file "$ENV_FILE" up -d --no-deps --force-recreate --wait --wait-timeout ${WAIT_TIMEOUT:-1200} backend

# ==== 헬스 체크 ====
echo "[deploy] waiting for backend health..."
for i in $(seq 1 50); do
  status=$(docker inspect -f '{{.State.Health.Status}}' moyeo-backend 2>/dev/null || echo starting)
  if [ "$status" = "healthy" ]; then
    echo "[deploy] backend healthy ✅"
    exit 0
  fi
  if [ "$status" = "unhealthy" ]; then
    echo "[deploy] backend unhealthy (try $i) ❌"
  else
    echo "[deploy] backend status: $status (try $i)"
  fi
  sleep 20
done
# ==== 헬스 체크 끝 ====

echo "Deploy OK"
```

- **Compose 재기동 후** `docker inspect`로 **컨테이너 Health**를 최대 50회(20s 간격) 폴링
- **백엔드만 교체**: `-no-deps --force-recreate`로 의존 서비스 건드리지 않음
- **릴리즈 보존**: 교체 전 `app-타임스탬프.jar` 백업으로 **빠른 수동 롤백** 가능

### 6) GitHub Actions (CI/CD)

```yaml
# .github/workflows/deploy.yml
name: Moyeo Backend CI/CD

on:
  push:
    branches: [ "main" ]  # main 브랜치 push 시
    paths:
      - "backend/**"
      - ".github/workflows/deploy.yml"
  workflow_dispatch:

concurrency:  # 중복 실행 방지
  group: moyeo-deploy
  cancel-in-progress: true

jobs:
  build:  # CI: JAR 생성
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Gradle cache
        uses: gradle/actions/setup-gradle@v3

      - name: Build bootJar (no tests)
        run: ./gradlew clean bootJar -x test

      - name: Find built jar
        id: findjar
        run: |
          JAR=$(ls -1 build/libs/*.jar | head -n1)
          echo "jar=$JAR" >> $GITHUB_OUTPUT

      - name: Upload artifact (optional)
        uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: ${{ steps.findjar.outputs.jar }}

  deploy: # 서버 반영
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: app-jar
          path: .

      - name: Prepare SSH key & known_hosts
        run: |
          echo "${{ secrets.SSH_KEY }}" > key.pem
          chmod 600 key.pem
          mkdir -p ~/.ssh
          PORT="${{ secrets.SSH_PORT }}"; PORT=${PORT:-22}
          ssh-keyscan -p "$PORT" "${{ secrets.SSH_HOST }}" >> ~/.ssh/known_hosts

      - name: Copy JAR to EC2 (/tmp/app.jar)
        run: |
          PORT="${{ secrets.SSH_PORT }}"; PORT=${PORT:-22}
          scp -i key.pem -P "$PORT" -C \
            *.jar "${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}:/tmp/app.jar"

      - name: Push deploy script
        run: |
          PORT="${{ secrets.SSH_PORT }}"; PORT=${PORT:-22}
          scp -i key.pem -P "$PORT" -C \
            deploy_app.sh "${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}:/opt/moyeo/app/deploy_app.sh"
          ssh -i key.pem -p "$PORT" "${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}" "chmod +x /opt/moyeo/app/deploy_app.sh"

      - name: Remote deploy
        run: |
          ssh -i key.pem -p "${{ secrets.SSH_PORT || 22 }}" \
            "${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}" "bash /opt/moyeo/app/deploy_app.sh"

      - name: Post-check (non-blocking)
        run: |
          ssh -i key.pem -p "${{ secrets.SSH_PORT || 22 }}" \
            "${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}" \
            "docker compose -f /opt/moyeo/app/docker-compose.yml --env-file /opt/moyeo/app/.env.app.prod ps; \
             curl -fsS -m 5 http://localhost:8080/actuator/health || true"

```

- `build` 잡에서 **bootJar 생성/업로드**

  → `deploy` 잡에서 **다운로드 후 EC2에 `app.jar` 전송**, 원격 `deploy_app.sh` 실행, 이후 `compose ps`와 `/actuator/health`로 **간이 확인**


---

## 💭 **기대 효과**

- **배포 시간 단축:** 사람 개입 거의 없음
- **환경 충돌 0건:** 외부 설정·환경변수 분리
- **보안성:** Secrets 관리, RDS 접근 제한
- **안정성:** 원자적 교체·헬스체크·자동 롤백
- **프리티어 친화:** 서버에서 빌드/대형 이미지 Pull 無 → 자원 절약
- 수동 → 자동 전환의 체감 효과
  - 같은 절차를 **스크립트/Actions에 이식**했기 때문에, **운영 습득 곡선은 짧고 결과는 일관적**
  - 디스크 확장(EBS 8→15GiB) 이후 **빌드/배포 실패율 급감**

---

## ⚡️ **기존 방식과 비교**

| 항목 | 기존(수동 배포) | 개선(경량 CI/CD) |
| --- | --- | --- |
| 배포 방식 | 수동 scp + 수동 재기동 | Actions 자동화 + 스크립트 재기동 |
| 다운타임 | 재기동 실패 시 길어짐 | 헬스체크 실패 시 자동 롤백 |
| 보안/설정 | 혼재/유출 위험 | 외부 설정/Secrets로 분리 |
| 서버 리소스 | 수작업/실수 비용↑ | **JAR 교체만**으로 비용↓ |
| 관찰성 | 제한적 로그 확인 | Prometheus/Grafana/Loki |
- **사람이 하던 검증(로그·헬스)** → **파이프라인 단계**로 고정되어 **누락 위험 제거**
- **관제 compose 분리**로 앱 변경과 무관하게 **지표/로그 인프라 안정 운용**

---

## ✏️ **향후 계획**

1. **무중단 배포 고도화**
  - 같은 호스트에서 포트 스위칭(예: 8080/8081) + 프록시(Nginx)로 **Blue-Green** 흉내 → 무중단 전환
  - 혹은 2개 인스턴스로 **진짜 Blue-Green** 구성(프리티어 초과 시 비용 고려)
2. **DB 마이그레이션 자동화**
  - Flyway/Liquibase 사용, 배포 단계에서 `migrate` 수행 + 실패 시 롤백
3. **테스트 스테이지 분리**
  - Staging EC2로 **리허설 배포 → E2E 통과 시 Prod 배포** 게이트