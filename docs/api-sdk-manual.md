# API SDK 설계·구현·배포 지침서

> 외부 REST/HTTP API를 Python 또는 TypeScript/JavaScript SDK로 제공하기 위한 범용 실무 기준  
> 지원 배포 대상: **PyPI**, **npm**

---

## 목차

| # | 문서 | 주요 내용 |
|---|------|-----------|
| 1–2 | [개요 및 규범 용어](01-overview.md) | 목적, 적용 범위, MUST/SHOULD 용어 정의 |
| 3 | [구현 전 확인 사항](02-pre-implementation.md) | API 계약 확인, 변경 영향 분석 |
| 4–5 | [언어·레지스트리 및 저장소 구조](03-project-structure.md) | 지원 조합, 릴리스 모드, 디렉토리 구조, 공개 API 경계 |
| 6 | [언어별 기술 스택](04-tech-stack.md) | Python/TypeScript 기본 도구 선택, `package.json` 필수 기준 |
| 7 | [HTTP Transport 설계](05-http-transport.md) | Client 생명주기, timeout, URL 구성, SSRF 방어 |
| 8 | [인증과 비밀정보](06-auth.md) | Credential 정책, OAuth 2.0 (RFC 9700) |
| 9–10 | [HTTP 오류 처리 · Pagination · Streaming](07-http-errors.md) | 2xx 처리, 오류 모델, retry/idempotency, pagination, streaming, rate limit |
| 11–12 | [Client 구조 · 데이터 모델](08-client-design.md) | Resource 설계, 사용 예시, 모델 설계, 호환성 정책 |
| 13 | [테스트 전략](09-testing.md) | 테스트 계층, endpoint별 검증 항목, integration test 규칙 |
| 14 | [로깅과 관측 가능성](10-observability.md) | 로그 기준, OpenTelemetry |
| 15 | [보안 검토](11-security.md) | 위험 항목별 구현 기준 |
| 16 | [패키징 기준](12-packaging.md) | `pyproject.toml`, npm 배포 전 확인 |
| 17–19 | [릴리스 · GitHub Actions · 품질 게이트](13-release.md) | 브랜치 흐름, tag 검증, Trusted Publishing, 품질 게이트 명령어 |
| 20–22 | [금지 사항 · 체크리스트 · 참고 자료](14-checklist.md) | 12개 금지 항목, 배포 전 체크리스트, 공식 레퍼런스 |
