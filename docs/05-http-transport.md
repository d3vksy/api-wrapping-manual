# 7. HTTP Transport 설계

## 7.1 Client 생명주기

**반드시**

- 연결 풀을 재사용하는 장수명 client를 제공합니다.
- 사용자가 client를 종료할 수 있도록 context manager 또는 명시적 close API를 제공합니다.
- 테스트를 위해 transport 또는 underlying client를 주입할 수 있도록 설계합니다.

**금지**

- endpoint 호출마다 새로운 HTTP session/client를 생성합니다.
- resource class가 auth, retry, response parsing을 개별적으로 중복 구현합니다.

## 7.2 Timeout과 connection limit

- 모든 네트워크 요청에는 timeout을 설정합니다.
- connect/read/write/pool timeout을 구분할 수 있는 구성을 제공합니다.
- streaming, batch, file upload/download처럼 timeout 특성이 다른 기능은 override 방식을 문서화합니다.
- 높은 동시성을 제공한다면 connection limit 및 caller-side concurrency 제한을 지원합니다.

## 7.3 URL과 요청 구성

- query parameter는 적절한 parameter encoding을 사용합니다.
- credential을 query string으로 전달하지 않습니다.
- 사용자 입력 URL을 임의로 서버 측 fetch 대상으로 사용하지 않습니다.
- 외부 URL 호출이 서비스 기능상 필수라면 allowlist, protocol 제한, private network 차단 등 SSRF 방어를 별도 설계합니다.
