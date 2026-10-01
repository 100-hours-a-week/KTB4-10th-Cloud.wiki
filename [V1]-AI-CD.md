## AI CD

현재 설계 기준 `main` Push 이후 실행함.

```text
main Push
→ Docker Image Build
→ GHCR Push
→ AWS 인증
→ SSM Send Command
→ AI EC2
→ docker pull / run
→ /health 확인
→ SSM 실행 결과 확인
```

아직 실제 배포를 실행하지 않을 경우 Workflow 파일을 `.github/workflows/` 밖에 보관하여 자동 실행을 비활성화할 수 있음.

### Workflow

```yml
name: KGB AI CD

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

env:
  AWS_REGION: ap-northeast-2
  IMAGE_NAME: ghcr.io/kgb/ai

jobs:
  ai-cd:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # --------------------------------
      # Docker Image Build & Push
      # --------------------------------

      # GHCR 로그인
      # GITHUB_TOKEN은 Workflow 실행 시 GitHub가 제공
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Image Tag 생성
      - name: Generate Image Tag
        id: image
        run: |
          SHORT_SHA=$(echo "${GITHUB_SHA}" | cut -c1-7)
          DATE=$(TZ="Asia/Seoul" date +%Y%m%d)
          echo "tag=${SHORT_SHA}-${DATE}" >> "$GITHUB_OUTPUT"

      # AI Docker Image Build
      - name: Build Docker Image
        run: |
          docker build \
            -t "${IMAGE_NAME}:${{ steps.image.outputs.tag }}" \
            .

      # Build한 Image를 GHCR에 저장
      - name: Push Docker Image
        run: |
          docker push "${IMAGE_NAME}:${{ steps.image.outputs.tag }}"

      # --------------------------------
      # AWS Authentication
      # --------------------------------

      # GitHub Actions에서 AWS API를 호출하기 위한 인증
      # V1에서는 IAM Access Key 방식 사용
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_AI_ACCESS_KEY }}
          aws-secret-access-key: ${{ secrets.AWS_AI_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      # --------------------------------
      # Deploy
      # --------------------------------

      # SSM을 통해 AI EC2에 배포 명령 전달
      - name: Send Deploy Command
        id: deploy
        env:
          IMAGE_TAG: ${{ steps.image.outputs.tag }}
          INSTANCE_ID: ${{ secrets.INSTANCE_ID }}
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "${INSTANCE_ID}" \
            --document-name "AWS-RunShellScript" \
            --parameters "commands=[
              \"cd /home/ubuntu/kgb-ai\",
              \"docker pull ${IMAGE_NAME}:${IMAGE_TAG}\",
              \"docker rm -f kgb-ai || true\",
              \"docker run -d --name kgb-ai --restart unless-stopped -p 8000:8000 --env-file .env ${IMAGE_NAME}:${IMAGE_TAG}\",
              \"for i in \$(seq 1 10); do curl -fsS http://localhost:8000/health && exit 0; sleep 3; done; docker logs kgb-ai; exit 1\"
            ]" \
            --query "Command.CommandId" \
            --output text)

          echo "command_id=${COMMAND_ID}" >> "$GITHUB_OUTPUT"

      # SSM 명령 완료 대기
      - name: Wait for Deploy Command
        env:
          INSTANCE_ID: ${{ secrets.INSTANCE_ID }}
        run: |
          aws ssm wait command-executed \
            --command-id "${{ steps.deploy.outputs.command_id }}" \
            --instance-id "${INSTANCE_ID}" || true

      # 배포 결과 확인
      - name: Check Deploy Result
        env:
          INSTANCE_ID: ${{ secrets.INSTANCE_ID }}
        run: |
          STATUS=$(aws ssm get-command-invocation \
            --command-id "${{ steps.deploy.outputs.command_id }}" \
            --instance-id "${INSTANCE_ID}" \
            --query "Status" \
            --output text)

          echo "Deploy status: ${STATUS}"

          if [ "${STATUS}" != "Success" ]; then
            echo "AI deployment failed."

            aws ssm get-command-invocation \
              --command-id "${{ steps.deploy.outputs.command_id }}" \
              --instance-id "${INSTANCE_ID}" \
              --query '{Output:StandardOutputContent,Error:StandardErrorContent}'

            exit 1
          fi

          echo "AI deployment succeeded."
```

참고: [aws-ssm-send-command (GitHub Marketplace)](https://github.com/marketplace/actions/aws-ssm-send-command)

### Image Tag

`latest`를 사용하지 않고 `{Commit SHA 앞 7자리}-{KST 생성일}` 형식 사용함.

예: `a81c29f-20260922`

배포된 Image와 Git Commit을 추적하기 위한 정책임.

### EC2 배포 방식

GitHub-hosted Runner에서 AI EC2로 직접 SSH 접속하지 않음. AWS Systems Manager의 **SSM Run Command**를 통해 배포 명령을 전달함.

```text
GitHub Actions
→ AWS SSM API
→ EC2 SSM Agent
→ Docker 배포 명령 실행
```

따라서 GitHub Actions를 위해 SSH 22번 포트를 개방할 필요 없음.

EC2에서는 대략 다음 순서로 배포함.

```bash
cd /home/ubuntu/kgb-ai
docker pull <AI_IMAGE>
docker rm -f kgb-ai || true
docker run -d \
  --name kgb-ai \
  --restart unless-stopped \
  -p 8000:8000 \
  --env-file .env \
  <AI_IMAGE>
```

Runtime 환경변수는 EC2의 `.env`를 `--env-file`로 Container에 전달함.

### 배포 성공 판정

Container 실행만으로 배포 성공으로 판단하지 않음. 배포 후 AI 서버의 Health Endpoint를 확인함.

```text
GET http://localhost:8000/health
```

Health Check 실패 시 Container 로그를 출력하고 SSM Command를 실패 처리함. GitHub Actions에서는 `get-command-invocation`으로 SSM 실행 상태를 조회하고 `Status != Success`인 경우 Workflow를 실패 처리함.

### 현재 AWS 인증 방식

현재 AI CD는 IAM Access Key 방식으로 AWS API 인증함.

```yaml
aws-access-key-id: ${{ secrets.AWS_AI_ACCESS_KEY }}
aws-secret-access-key: ${{ secrets.AWS_AI_SECRET_ACCESS_KEY }}
```

Backend는 OIDC 기반 IAM Role Assume 방식을 사용하고 있으므로 **AI도 추후 OIDC 방식으로 통일 예정**임. 인증 방식을 변경하더라도 SSM 기반 배포 흐름 자체는 유지 가능함.

## Docker 기반 AI 서비스 실행

AI 서비스를 Docker 컨테이너로 배포하면 환경에 관계없이 동일한 실행 환경을 유지할 수 있음.

### Dockerfile

```dockerfile
FROM python:3.14-slim

WORKDIR /app

# uv 실행파일 복사
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# 의존성 정의 및 Lock 파일 복사
COPY pyproject.toml uv.lock ./

# Lock 파일 기준 의존성 설치
# 개발용 의존성(Ruff)은 이미지에서 제외
RUN uv sync --frozen --no-dev

# 코드 복사
COPY . .

EXPOSE 8000

# FastAPI 서버 실행
CMD ["uv", "run", "--no-sync", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 컨테이너 실행 명령어

```bash
docker build -t ghcr.io/kgb/ai:<IMAGE_TAG> .

docker run -d \
  --name ai \
  --restart unless-stopped \
  -p 8000:8000 \
  --env-file .env \
  ghcr.io/kgb/ai:<IMAGE_TAG>
```

### 요약

1. PR 생성 및 변경 시 코드 규칙, 포맷, 의존성 설치 가능 여부 검증 (main 대상 PR에서는 Docker 이미지 빌드 가능 여부까지 확인)
2. Docker 이미지 빌드 후 GHCR에 업로드
3. Commit SHA와 이미지 생성일을 기반으로 생성한 Tag의 Docker Image를 GHCR에서 Pull하여 배포

기대 효과: AI 서비스 배포가 자동화되어 운영 부담 감소, 버그 발생 시 즉시 수정 및 재배포 가능.