AI 서버에서 발생하는 애플리케이션 로그를 중앙에서 확인할 수 있도록 CloudWatch Logs를 사용하기로 했다.

현재 AI 서버는 FastAPI/Uvicorn 기반으로 동작하며, 애플리케이션에서 필요한 로그를 JSON 형태로 stdout에 출력하고 있다.

```
{
  "time": "2026-09-30T14:32:02.652+09:00",
  "level": "INFO",
  "event": "llm_call",
  "llm_mode": "fake",
  "elapsed_sec": 50.0
}
```

Uvicorn의 요청별 Access Log는 부하 테스트 시 요청 수만큼 로그가 발생해 로그량이 크게 증가할 수 있어 `--no-access-log` 옵션으로 비활성화되어 있다. 대신 LLM 호출, 오류 등 확인이 필요한 애플리케이션 로그를 별도로 남기는 구조로 구성되어 있다.

### Docker 로그 저장 방식 확인

AI 컨테이너의 Logging Driver를 확인했다.

```
docker inspect kgb-ai --format '{{json .HostConfig.LogConfig}}'
```

```
{"Type":"json-file","Config":{}}
```

현재 Docker의 `json-file` Logging Driver를 사용하고 있기 때문에 애플리케이션이 stdout/stderr로 출력한 로그는 EC2 호스트의 Docker 로그 파일에 저장된다.

실제 로그 파일 위치

```
docker inspect kgb-ai --format '{{.LogPath}}'
```

```
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```


### CloudWatch Logs 수집 방식

EC2에 CloudWatch Agent를 설치해 Docker가 저장한 로그 파일을 수집하도록 구성했다.
애플리케이션은 로그 생성까지만 담당하고, AWS로 로그를 전달하는 역할은 인프라 영역의 CloudWatch Agent가 담당하도록 역할을 분리했다.

```
AI Application
       ↓
JSON stdout / stderr
       ↓
Docker json-file
       ↓
CloudWatch Agent
       ↓
CloudWatch Logs
```

CloudWatch Agent는 Memory, Disk 등의 추가 Metric도 수집할 수 있지만 현재는 **로그 수집 용도로만 사용**

EC2의 CPU, Network 등 기본 인프라 Metric은 CloudWatch의 기본 EC2 Metric을 사용하고, Backend와 AI 애플리케이션 내부 Metric은 Prometheus에서 수집할 예정이므로 CloudWatch Agent에서 별도의 Metric 수집은 설정하지 않았다.

### 로그 수집 경로

Docker 로그 파일 경로에는 Container ID가 포함된다.

```
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```

컨테이너를 다시 생성하면 Container ID가 변경되므로 특정 Container ID를 CloudWatch Agent 설정에 고정하지 않고 현재 AI EC2에는 AI 컨테이너 하나만 실행되고 있어 다음 경로를 수집하도록 설정했다.

```
/var/lib/docker/containers/*/*-json.log
```

추후 동일 EC2에서 여러 컨테이너를 실행하게 되면 다른 컨테이너의 로그까지 함께 수집될 수 있으므로 로그 수집 경로나 Log Group 구조를 다시 분리할 필요가 있다.

### IAM 권한

CloudWatch Agent가 EC2에서 CloudWatch Logs로 로그를 전송할 수 있도록 AI EC2에 연결된 IAM Role에 AWS 관리형 정책인 다음 Policy를 추가했다.

```
CloudWatchAgentServerPolicy
```

구조는 다음과 같다.

```
AI EC2
  ↓
IAM Role
  ↓
CloudWatchAgentServerPolicy
  ↓
CloudWatch Agent
  ↓
CloudWatch Logs
```

`CloudWatchAgentServerPolicy`에는 CloudWatch Metric 관련 권한도 포함되어 있지만 현재 Agent 설정에는 로그 수집만 구성했다.

### CloudWatch Agent 설정

CloudWatch Agent 설정 파일을 다음과 같이 작성했다.
[로그 섹션 참조](https://docs.aws.amazon.com/ko_kr/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)

```
sudo nano /opt/aws/amazon-cloudwatch-agent/etc/cloudwatch-agent.json
```

```
{
  "agent": {
    "region": "ap-northeast-2"
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/lib/docker/containers/*/*-json.log",
            "log_group_name": "/kgb/ai/prod/application",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

Log Stream은 `{instance_id}`를 사용해 로그를 발생시킨 EC2 인스턴스를 구분하도록 했다.

### Agent 설정 적용

작성한 설정을 CloudWatch Agent에 적용하고 Agent를 시작했다.
[Agent 시작](https://docs.aws.amazon.com/ko_kr/AmazonCloudWatch/latest/monitoring/start-CloudWatch-Agent-on-premise-SSM-onprem.html)

```
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/cloudwatch-agent.json
```

각 옵션의 의미

```
-a fetch-config  → 작성한 설정을 Agent에 적용
-m ec2           → EC2 환경에서 실행
-s               → 설정 적용 후 Agent 시작
-c file:...      → 사용할 설정 파일 지정
```

실행 상태는 다음 명령으로 확인했다.

```
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

![[Pasted image 20260930181416.png]]

설정 적용 후 CloudWatch Logs에서 Log Group이 생성되고, EC2 Instance ID를 이름으로 하는 Log Stream에 실제 AI 로그가 유입되는 것을 확인함

<img width="3714" height="1044" alt="image" src="https://github.com/user-attachments/assets/fff77865-7039-44d9-8b44-d2aa5182928a" />

### 로그 보존 기간

CloudWatch Logs에 로그를 무기한 보관할 필요는 없다고 판단해 현재 Log Group의 **보존 기간을 7일로 설정**했다.

현재 프로젝트는 장기 운영 서비스가 아니라 개발 및 부하 테스트 과정에서 로그를 확인하는 목적이 크기 때문에 7일이면 최근 장애와 테스트 결과를 확인하기에 충분하다고 판단했다.

Docker에 저장되는 로컬 로그는 컨테이너 재시작 시 삭제된다.

```
Docker json-file
→ EC2 로컬 디스크에 저장되는 원본 로그

CloudWatch Logs
→ Agent가 전송한 로그의 보존 기간을 7일로 관리
```