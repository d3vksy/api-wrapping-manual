# 3. 구현 시작 전 확인 사항

## 3.1 API 계약 확인

endpoint를 구현하기 전에 다음 근거 중 하나를 확보합니다.

- API 제공자의 공식 문서
- 공식 OpenAPI/JSON Schema
- 제공자 또는 팀이 승인한 request/response fixture

다음 항목은 추측으로 구현하지 않습니다.

| 확인 대상               | 예                                                   |
| ----------------------- | ---------------------------------------------------- |
| Base URL 및 API version | `https://api.example.com/v1/`                        |
| 인증 방식               | API key, Bearer token, OAuth 2.0                     |
| 요청 방식               | method, path, parameters, content type               |
| 응답 구조               | success body, null/optional field, pagination cursor |
| 오류 계약               | status code, application error code, request ID      |
| 제한 정책               | rate limit, retry 가능 조건, upload/download 제한    |
| 특수 기능               | webhook, streaming, async job, idempotency key       |

## 3.2 변경 영향 확인

기존 SDK를 변경할 때에는 다음을 확인합니다.

- 공개 import/export 경로
- public method signature 및 반환 타입
- 오류 클래스와 오류 정보 보존 방식
- 동기/비동기 API의 기능 일치 여부
- Python SDK와 npm SDK를 모두 제공할 경우 공통 API 계약의 일치 여부
- breaking change, deprecation, semantic versioning 영향
