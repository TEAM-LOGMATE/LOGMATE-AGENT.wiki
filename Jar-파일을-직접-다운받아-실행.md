
## 1. Download

아래 링크에서 최신 버전의 LogMate Agent를 다운로드하세요.

LOGMATE-AGENT V1.0.0 [**[Download Latest Release](https://github.com/TEAM-LOGMATE/LOGMATE-AGENT/releases/download/v1.0.0/LOGMATE-AGENT-1.0.0.jar)**]

> 배포 파일명 예시
> 
> 
> `LOGMATE-AGENT-1.0.0.jar`
> 

---

## 2. Requirements

| 항목 | 최소 요구사항 |
| --- | --- |
| **Java Runtime (JRE)** | 17 이상 |
| **Network** | LogMate API 서버 접근 가능 |
| **권한** | 실행 폴더에 쓰기 권한 필요 (메타데이터 저장용) |

> 💡 Java가 설치되어 있지 않다면 Adoptium Temurin JRE 17+을 설치하세요.
> 

---

## 3. Run (실행 방법)

다운로드 받은 JAR 파일을 아래 명령으로 실행합니다.

```bash
java -jar LOGMATE-AGENT-1.0.0.jar --agentId={YOUR_AGENT_ID} --email={YOUR_EMAIL} --password={YOUR_PASSWORD}

```

예시

```bash
java -jar LOGMATE-AGENT-1.0.0.jar --agentId=f78d3220-e933-4805-bf0f-d1270083fe9e \
    --email=admin@logmate.io \
    --password=1234

```

> 실행 시 자동으로 인증 후 구성(config)을 서버에서 받아오며,
> 
> 
> 로그 수집 파이프라인이 자동으로 시작됩니다.
> 

---

## 4. 설명

| 옵션 | 설명 |
| --- | --- |
| `--agentId` | 서버에 등록된 Agent의 고유 ID (UUID) |
| `--email` | 사용자 이메일 |
| `--password` | 사용자 비밀번호 |

> 이메일/비밀번호는 API 서버에서 발급받은 Agent 계정 정보와 일치해야 합니다.
>