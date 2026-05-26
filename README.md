# API Wrapping Manual

외부 HTTP API를 **Python SDK(PyPI)** 또는 **TypeScript/JavaScript SDK(npm)** 로 래핑할 때 필요한 설계, 구현, 테스트, 보안, 릴리스 기준을 정리한 실무 지침서입니다.

## 지원 범위

| SDK 구현 | 패키지 레지스트리 | 기본 배포 산출물 |
|---|---|---|
| Python | PyPI | wheel, sdist, typing metadata |
| TypeScript | npm | JavaScript build, `.d.ts`, package metadata |
| JavaScript | npm | JavaScript build, JSDoc 또는 declaration 정책 |

## 문서

- [API SDK 설계·구현·배포 지침서](docs/api-sdk-manual.md) — 전체 목차
  - [개요 및 규범 용어](docs/01-overview.md)
  - [구현 전 확인 사항](docs/02-pre-implementation.md)
  - [언어·레지스트리 및 저장소 구조](docs/03-project-structure.md)
  - [언어별 기술 스택](docs/04-tech-stack.md)
  - [HTTP Transport 설계](docs/05-http-transport.md)
  - [인증과 비밀정보](docs/06-auth.md)
  - [HTTP 오류 처리 · Pagination · Streaming](docs/07-http-errors.md)
  - [Client 구조 · 데이터 모델](docs/08-client-design.md)
  - [테스트 전략](docs/09-testing.md)
  - [로깅과 관측 가능성](docs/10-observability.md)
  - [보안 검토](docs/11-security.md)
  - [패키징 기준](docs/12-packaging.md)
  - [릴리스 · GitHub Actions · 품질 게이트](docs/13-release.md)
  - [금지 사항 · 체크리스트 · 참고 자료](docs/14-checklist.md)
- [GitHub Actions 예제 사용법](examples/github-actions/README.md)
- [CI 예제](examples/github-actions/ci.yml)
- [태그 기반 배포 예제](examples/github-actions/publish.yml)

## 기본 릴리스 흐름

```text
feature branch
  → beta 브랜치에서 통합 검증
  → beta → main 병합
  → main에 포함된 커밋에 vX.Y.Z 태그 추가
  → GitHub Actions 실행
      ├─ Python SDK: PyPI publish
      └─ npm SDK: npm publish
```

`beta` 브랜치는 통합 검증을 위한 브랜치입니다. production 배포는 `main`에 포함된 커밋을 가리키는 stable version tag가 push된 경우에만 수행하는 방식을 기본으로 합니다.

## 핵심 원칙

1. 공식 API 계약 또는 승인된 fixture를 근거로 구현합니다.
2. HTTP 성공 응답은 `200`만이 아니라 필요한 전체 `2xx` 의미론에 맞게 처리합니다.
3. timeout, retry, idempotency, pagination, streaming, 오류 모델을 공개 SDK 계약의 일부로 다룹니다.
4. credential과 사용자 데이터가 소스 코드, 로그, fixture, trace, distribution artifact에 포함되지 않도록 합니다.
5. 기본 CI 테스트는 외부 네트워크 없이 결정론적으로 수행하며, 실제 API 연동 테스트는 sandbox와 명시적 opt-in으로 분리합니다.
6. package publish에는 장기 저장 토큰보다 GitHub Actions OIDC 기반 Trusted Publishing을 우선합니다.

## 활용 방식

이 저장소의 본문은 팀 내부 개발 표준, 외부 협업 기준 또는 새 SDK 프로젝트의 설계 체크리스트로 사용할 수 있습니다. `examples/`의 workflow는 실제 SDK 저장소 구조와 package 경로에 맞게 복사·수정하여 사용합니다.

## 주요 참고 자료

- RFC 9110 — HTTP Semantics: <https://www.rfc-editor.org/rfc/rfc9110.html>
- RFC 9700 — OAuth 2.0 Security Best Current Practice: <https://www.rfc-editor.org/rfc/rfc9700.html>
- OWASP API Security Top 10: <https://owasp.org/API-Security/>
- Python Packaging User Guide: <https://packaging.python.org/>
- PyPI Trusted Publishing: <https://docs.pypi.org/trusted-publishers/>
- npm Trusted Publishing: <https://docs.npmjs.com/trusted-publishers/>
- GitHub Actions documentation: <https://docs.github.com/actions>
- TypeScript declaration publishing: <https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html>
- PEP 561 — Distributing and Packaging Type Information: <https://peps.python.org/pep-0561/>
