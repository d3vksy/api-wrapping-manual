# 14. 로깅, 관측 가능성, 개인정보

## 14.1 로그 기준

**기본적으로 기록 가능한 값**

- HTTP method
- endpoint template (`/users/{id}` 형태 권장)
- status code
- duration
- retry count
- provider request ID

**기본적으로 기록하지 않는 값**

- authorization header, API key, cookie
- refresh/access token
- 전체 request/response body
- 개인정보가 포함될 수 있는 query string
- signed download URL 전체 값

## 14.2 Telemetry

OpenTelemetry 등 관측 기능을 제공하는 경우:

- 사용자가 활성화하거나 기존 instrumentation과 충돌하지 않는 방식을 선택합니다.
- high-cardinality identifier와 secret을 attribute로 추가하지 않습니다.
- route template과 status, duration 위주의 metric/span을 권장합니다.
