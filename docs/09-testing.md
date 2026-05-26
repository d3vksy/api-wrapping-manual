# 13. 테스트 전략

## 13.1 테스트 계층

기본 CI 테스트는 네트워크 없이 결정론적으로 실행합니다.

| 종류          |       기본 CI |                실제 network | 목적                                        |
| ------------- | ------------: | --------------------------: | ------------------------------------------- |
| Unit          |          필수 |                        금지 | validation, request 조합, parser, 오류 변환 |
| Contract      |          필수 | 금지 또는 sanitised fixture | API schema/fixture 호환성                   |
| Integration   | 선택 workflow |                        허용 | sandbox API 연동                            |
| Release smoke |          권장 |                        허용 | release 직전 최소 기능 검증                 |

## 13.2 Endpoint별 필수 검증

- `200`, `201`, `202`, `204` 등 지원하는 성공 status
- invalid input과 malformed JSON
- `401`, `403`, `404`, `409`, `429`, `5xx`
- request ID 및 `Retry-After` 보존
- timeout/connection error mapping
- pagination 종료 조건과 cursor 전달
- retry 대상/비대상 operation 구분
- secret이 log, repr, exception snapshot에 노출되지 않는지
- client close/aclose 또는 resource release 동작
- npm SDK라면 build output, exports, declarations 검증
- Python SDK라면 wheel/sdist 및 `py.typed` 포함 여부 검증

## 13.3 Integration Test 규칙

- sandbox 또는 test tenant에서만 실행합니다.
- production credential과 production write endpoint를 자동 테스트에 사용하지 않습니다.
- 명시적 환경변수 또는 별도 workflow로만 실행합니다.
- 생성 데이터에 cleanup 전략을 둡니다.
- recording fixture를 사용할 경우 credential과 개인정보를 제거한 뒤 저장합니다.
