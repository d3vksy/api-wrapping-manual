# 9. HTTP 의미론과 오류 처리 · 10. Pagination, Streaming, Rate Limit

## 9. HTTP 의미론과 오류 처리

### 9.1 성공 응답

HTTP 성공 응답을 `200` 하나로 제한하지 않습니다. endpoint 계약에 따라 필요한 `2xx`를 처리합니다.

| Status                | 처리 예                                           |
| --------------------- | ------------------------------------------------- |
| `200 OK`              | JSON/body 파싱                                    |
| `201 Created`         | 생성 결과 및 필요 시 location 처리                |
| `202 Accepted`        | 비동기 작업 상태 반환                             |
| `204 No Content`      | body JSON 파싱 없이 empty result 또는 `None` 처리 |
| `206 Partial Content` | range download 지원 시 처리                       |

### 9.2 오류 모델

공개 오류 모델은 다음 정보를 보존할 수 있어야 합니다.

- HTTP status code
- 제공자의 structured error code
- 안전하게 정제된 message
- request/correlation ID
- `Retry-After` 또는 retry 관련 metadata

Python에서는 built-in `PermissionError`와 혼동되는 이름을 공개 SDK 오류로 사용하지 않고 `AuthorizationError`처럼 명확한 이름을 사용합니다.

권장 범주:

| 오류                  | 의미                               |
| --------------------- | ---------------------------------- |
| `ConfigurationError`  | SDK 설정 또는 credential 누락      |
| `TransportError`      | DNS, TLS, connection, timeout 실패 |
| `AuthenticationError` | 인증 실패 (`401`)                  |
| `AuthorizationError`  | 권한 부족 (`403`)                  |
| `NotFoundError`       | 리소스 없음 (`404`)                |
| `ConflictError`       | 충돌 (`409`)                       |
| `RateLimitError`      | 호출 제한 (`429`)                  |
| `ServerError`         | 제공자 서버 오류 (`5xx`)           |

### 9.3 Retry와 idempotency

자동 retry는 안전성과 중복 실행 위험을 함께 고려합니다.

**일반적으로 retry 가능한 조건**

- 일시적인 연결 실패 또는 timeout 중 재시도 가능하도록 정의된 경우
- `429`, `502`, `503`, `504`
- GET/HEAD 등 안전하거나 API 계약상 멱등인 operation

**반드시**

- exponential backoff와 jitter를 적용합니다.
- 서버가 `Retry-After`를 제공하면 이를 우선 고려합니다.
- 결제, 주문 생성, 리소스 생성 POST는 제공자가 지원하는 idempotency key를 설정한 경우에만 자동 retry합니다.
- 최대 횟수와 총 대기 시간은 configuration으로 노출합니다.

---

## 10. Pagination, Streaming, Rate Limit

### 10.1 Pagination

목록 endpoint는 전체 데이터를 무조건 메모리에 적재하지 않습니다.

- page 또는 cursor metadata를 모델링합니다.
- Python은 `iter_items()` / `aiter_items()` 형태를 권장합니다.
- TypeScript는 async iterator 또는 명시적 pagination helper를 권장합니다.
- page size 상한과 최대 조회 제한을 문서화합니다.

### 10.2 Streaming과 파일 다운로드

- 대용량 response에는 streaming API를 제공합니다.
- content length 제한, 저장 위치 정책, content type 또는 checksum 검증 필요성을 결정합니다.
- 파일 body 또는 대량 payload 전체를 로그와 tracing span에 기록하지 않습니다.

### 10.3 Rate Limit

API 제공자가 rate limit header 또는 응답 metadata를 정의한 경우 SDK가 해당 정보를 접근 가능하게 만들 수 있습니다. 단, 공식 계약 없이 특정 header 명칭을 가정하지 않습니다.
