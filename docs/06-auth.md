# 8. 인증과 비밀정보

## 8.1 Credential 정책

**반드시**

- credential이 누락되면 명확한 configuration 오류를 반환합니다.
- API key, access token, refresh token, client secret을 코드, fixture, snapshot, 로그, trace attribute 또는 package artifact에 기록하지 않습니다.
- integration test credential은 secret manager 또는 CI secret/OIDC 기반으로만 주입합니다.
- configuration object의 문자열 표현에는 secret redaction을 적용합니다.

**금지**

- 작동 가능한 fallback API key를 library 코드에 포함합니다.
- README 예제에 실제 secret처럼 오인될 수 있는 credential을 제공합니다.
- 오류 메시지에 전체 authorization header 또는 민감 응답 body를 포함합니다.

## 8.2 OAuth 2.0

OAuth를 지원하는 경우 RFC 9700을 보안 기준으로 적용합니다.

- authorization code flow에는 제공자 정책에 맞는 PKCE, redirect URI 검증, state/nonce 보호를 적용합니다.
- refresh token 저장, 회전, 폐기 정책을 문서화합니다.
- 동시 refresh 요청의 race condition을 처리합니다.
- 신규 구현에서 implicit grant 또는 resource owner password 방식에 의존하지 않습니다.
