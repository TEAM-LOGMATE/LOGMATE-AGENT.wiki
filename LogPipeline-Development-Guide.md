# 1. LogPipeline 구조 및 실행 흐름

## 개요

LogPipeline은 로그 수집부터 처리(파싱, 병합, 필터링), 전송까지의 전체 흐름을 구성하는 핵심 실행 단위입니다. 하나의 Pipeline은 하나의 로그 파일 수집 흐름을 담당하며, 다음과 같은 구성 요소로 이루어집니다.

## 구성 요소

* **Tailer**: 로그 파일을 실시간으로 읽어오는 수집기 (`FileLogTailer`)
* **Listener**: Tailer가 읽은 로그를 받아 처리 로직을 컨트롤하는 이벤트 트리거 (`DefaultLogListner`)
* **Merger**: 멀티라인 로그를 하나로 병합 
(`MultilineProcessor`)
* **Parser**: 문자열 로그를 구조화된 객체로 파싱(`SpringBootLogParser`, `TomcatAccessLogParser`)
* **Filter**: 조건에 따라 로그를 필터링 (`SpringBootLogFilter`, `TomcatAccessLogFilter`, `NonLogFilter`)
* **Exporter**: 최종 로그를 외부로 전송 (`HttpLogExporter` 등)

## 실행 흐름

```
Tailer (rawLine)
→ Listener (이벤트 트리거)
 → Merger (멀티 라인 처리)
   → Parser (포맷에 따라 객체 변환)
     → Filter (필터링 규칙 적용)
       → Exporter (로그 전송)
```

## 설정 연동

| 설정 항목 | 설명 |
|-----------|------|
| `LogPipelineConfig` | 파이프라인 하나의 전체 설정 (JSON 배열 형태로 여러 개 구성 가능) |
| `TailerConfig` | 로그 파일 경로, 읽기 간격, 메타데이터 경로 등 |
| `MultilineConfig` | 멀티라인 활성화 여부, 최대 줄 수 등 |
| `ParserConfig` | 파서 종류 (`springboot`, `tomcat`), 시간 포맷 등 |
| `FilterConfig` | 로그 필터링 조건 (레벨, 키워드, 시간 등) |
| `ExporterConfig` | 전송 URL, 압축 여부, 재시도 조건 등 |

---

# 2. 설정 구조 해설

TailMate는 설정 파일(JSON)을 통해 파이프라인 구성을 주입받으며, 내부적으로 DTO로 파싱됩니다.
본 문서에 포함된 예시는 SpringBoot 로그 포맷 기준이며, Parser 설정에 따라 세부 항목은 달라질 수 있습니다.
## 최상위 구조

```json
{
  "etag": "config-dto-etag-12345",
  "agentConfig": { ... },
  "pullerConfig": { ... },
  "logPiplineConfig": [ ... ]
}
```

| 키                  | 설명                               |
| ------------------ | -------------------------------- |
| `etag`             | 전체 설정에 대한 ETag (변경 감지를 위한 버전 태그) |
| `agentConfig`      | 에이전트 ID 및 인증 관련 설정               |
| `pullerConfig`     | 설정 동기화 주기 및 서버 URL               |
| `logPiplineConfig` | 여러 로그 파이프라인 설정 배열                |


## agentConfig

```json
{
  "agentId": "agent-001",
  "accessToken": "abc123xyz456token",
  "etag": "agent-config-etag-001"
}
```
| 항목            | 설명                        |
| ------------- | ------------------------- |
| `agentId`     | 에이전트 고유 식별자 (서버 등록 시 필요)  |
| `accessToken` | 인증 토큰 (HTTP 요청 시 헤더에 포함됨) |
| `etag`        | 해당 설정의 변경 여부를 확인하기 위한 태그  |

## pullerConfig

```json
{
  "pullURL": "http://localhost:3000",
  "intervalSec": 30,
  "etag": "puller-config-etag-001"
}
```
| 항목            | 설명                      |
| ------------- | ----------------------- |
| `pullURL`     | 설정 서버 URL (API 서버)      |
| `intervalSec` | 설정 동기화 주기 (초 단위)        |
| `etag`        | puller 설정의 변경 여부 확인용 태그 |


## logPipelineConfig

```json
{
  "thNum": 1,
  "tailer": {
    "filePath": "sample.log",
    "readIntervalMs": 1000,
    "metaDataFilePathPrefix": "/var/log/meta"
  },
  "multiline": {
    "enabled": true,
    "maxLines": 10
  },
  "parser": {
    "type": "springboot",
    "config": {
      "timestampPattern": "yyyy-MM-dd HH:mm:ss",
      "timezone": "Asia/Seoul"
    }
  },
  "filter": {
    "allowedLevels": ["ERROR", "WARN"],
    "allowedLoggers": [],
    "requiredKeywords": [],
    "after": "2025-08-04T15:25:34"
  },
  "exporter": {
    "pushURL": "https://stream.logmate.io/ingest",
    "compressEnabled": true,
    "retryIntervalSec": 5,
    "maxRetryCount": 3
  }
}

```
| 항목      | 설명                          |
| ------- | --------------------------- |
| `thNum` | 쓰레드 번호 또는 순서 (내부 파이프라인 구분용) |

### tailer
| 항목                       | 설명                        |
| ------------------------ | ------------------------- |
| `filePath`               | 수집 대상 로그 파일 경로            |
| `readIntervalMs`         | 파일 읽기 주기 (밀리초)            |
| `metaDataFilePathPrefix` | 메타 정보 저장 경로 (offset 기록 등) |

### multiline
| 항목         | 설명                  |
| ---------- | ------------------- |
| `enabled`  | 멀티라인 수집 여부          |
| `maxLines` | 하나의 로그로 병합할 최대 라인 수 |

### parser
| 항목                        | 설명                                  |
| ------------------------- | ----------------------------------- |
| `type`                    | 로그 파서 종류 (`springboot`, `tomcat` 등) |
| `config.timestampPattern` | 타임스탬프 포맷                            |
| `config.timezone`         | 로그 시간대 (Asia/Seoul 등)               |

### filter
| 항목                 | 설명                            |
| ------------------ | ----------------------------- |
| `allowedLevels`    | 허용 로그 레벨 (`ERROR`, `WARN`, 등) |
| `allowedLoggers`   | 허용 Logger 이름 (빈 배열은 무시)       |
| `requiredKeywords` | 필수 키워드 포함 조건 (모든 단어 포함)       |
| `after`            | 해당 시간 이후의 로그만 허용 (ISO 포맷)     |

### exporter
| 항목                 | 설명                |
| ------------------ | ----------------- |
| `pushURL`          | 로그를 전송할 대상 API 주소 |
| `compressEnabled`  | GZIP 등 압축 여부      |
| `retryIntervalSec` | 전송 실패 시 재시도 간격    |
| `maxRetryCount`    | 최대 재시도 횟수         |

---

# 3. 로그 파서 개발 가이드

## 목적

TailMate에서 새로운 포맷 로그를 수집하고자 할 때, LogParser 인터페이스를 구현하면 간단히 확장 가능합니다.

## 인터페이스 구조

```java
public interface LogParser {

  ParsedLogData parse(String rawLine);
  boolean isFormatCorrect(String rawLine);
}

```
* isFormatCorrect(String rawLine): 해당 라인이 이 파서의 대상 포맷인지 여부 판단

* parse(String rawLine): 실제 로그 데이터를 파싱하여 ParsedLogData로 반환

## 구현 순서
1. `ParsedLogData` 인터페이스 구현 (e.g., `MyParsedLogData`)
2. `LogParser` 인터페이스 구현 (e.g., `MyCustomLogParser`)
3. `parse()` 메서드 구현 → 포맷에 맞는 필드 추출 및 `ParsedLogData` 반환.
4. `isFormatCorrect()` 메서드 구현 → parse 메소드를 활용하여 로그 라인의 포맷 여부 확
5. 파싱 성공 시 1번에서 구현한 `ParsedLog` 객체 반환
6. `LogPiplineComponentRegistry` 에 `LogParser` 구현체 등록

## 구현체 패키지 위치

`com.logmate.processor.parser.impl`

## 팁

* ParsedLogData 안에서 timestamp, level, message, userCode 등의 필드를 정의하세요.
* 파싱에 실패한다면 isFormatCorrect 필드를 false로 설정하여 반환하세요.
* 다수의 파서가 등록되어 있어도 설정된 하나만 활성화됩니다.


# 4. 로그 필터 개발 가이드

## 목적

TailMate는 파싱된 로그를 전송하기 전에 `LogFilter` 인터페이스를 통해 로그를 선별적으로 필터링할 수 있습니다.  
로그의 레벨, 메시지 내용, 사용자 코드 등 다양한 기준에 따라 로그를 포함하거나 제외할 수 있습니다.

## 인터페이스 구조

```java
public interface LogFilter {
  boolean accept(ParsedLogData log);
}
```
* `accept()`는 로그를 전송 대상에 포함할지 여부를 반환합니다.

    * `true` → 로그 전송됨

    * `false` → 로그 무시됨
## 구현 순서

1. `LogFilter` 인터페이스 구현 (e.g., `MyCustomLogFilter`)
2. `accept()`에서 `ParsedLogData`의 필드를 기반으로 필터링 로직 작성
3. `LogPipelineComponentRegistry` 필터 등록

## 패키지 위치

`com.logmate.processor.parser.impl`

