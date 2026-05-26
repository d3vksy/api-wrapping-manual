# 20. 금지 사항 · 21. 완료 체크리스트 · 22. 참고 자료

## 20. 금지 사항

1. 공식 문서 또는 승인된 fixture 확인 없이 endpoint, auth header, field, rate-limit header를 추정하여 구현하지 않습니다.
2. 실제 API key 또는 작동 가능한 fallback credential을 코드, 테스트, 예제에 추가하지 않습니다.
3. 요청마다 새 HTTP client/session을 생성하지 않습니다.
4. 성공 응답을 `200` 하나로만 처리하지 않습니다.
5. idempotency 보장 없이 결제·주문·리소스 생성 요청을 자동 retry하지 않습니다.
6. 기본 CI 테스트에서 실제 외부 API를 호출하지 않습니다.
7. secret 또는 전체 사용자 payload를 로그, trace, fixture, distribution artifact에 저장하지 않습니다.
8. 공개 API 변경을 changelog 또는 migration 안내 없이 배포하지 않습니다.
9. `beta` 브랜치 push를 production PyPI/npm 배포 trigger로 사용하지 않습니다.
10. tag가 `main`에 포함된 commit을 가리키는지 확인하지 않고 publish하지 않습니다.
11. npm build output, declarations 또는 publish file 목록을 확인하지 않고 게시하지 않습니다.
12. arbitrary user-supplied URL을 검증 없이 서버 측 fetch 대상으로 사용하지 않습니다.

---

## 21. 완료 체크리스트

### API 계약

- [ ] 공식 API 문서, schema 또는 승인된 fixture를 확인했습니다.
- [ ] 인증, 오류 schema, pagination, retry/idempotency 정책을 문서화했습니다.
- [ ] 미확인 사항을 추측으로 구현하지 않았습니다.

### 구현

- [ ] 장수명 client 및 resource release 방식을 제공합니다.
- [ ] timeout과 필요한 connection/concurrency 제한을 정의했습니다.
- [ ] 필요한 전체 `2xx` 및 empty response 처리가 올바릅니다.
- [ ] 구조화된 오류 모델과 typed public model을 제공합니다.
- [ ] pagination/streaming/rate-limit 지원 범위를 명시했습니다.

### 보안

- [ ] credential과 개인정보가 코드, 로그, fixture, trace, artifact에 노출되지 않습니다.
- [ ] OAuth가 있으면 RFC 9700 기준으로 검토했습니다.
- [ ] SSRF와 resource exhaustion 위험을 검토했습니다.

### 테스트와 배포

- [ ] unit 및 contract test가 offline으로 통과합니다.
- [ ] integration test는 sandbox 기반 opt-in으로 분리했습니다.
- [ ] 대상 언어의 lint, type check, test, build, package check가 통과합니다.
- [ ] tag/version/main ancestry 검증을 publish workflow에 포함했습니다.
- [ ] PyPI/npm 배포 인증은 승인된 Trusted Publishing 구성을 사용합니다.
- [ ] breaking/deprecation 변경은 release note에 기록했습니다.

---

## 22. 참고 자료

- IETF, RFC 9110 HTTP Semantics: <https://www.rfc-editor.org/rfc/rfc9110.html>
- IETF, RFC 9700 OAuth 2.0 Security Best Current Practice: <https://www.rfc-editor.org/rfc/rfc9700.html>
- OWASP API Security Top 10: <https://owasp.org/API-Security/>
- HTTPX documentation: <https://www.python-httpx.org/>
- Python Packaging User Guide — Writing `pyproject.toml`: <https://packaging.python.org/en/latest/guides/writing-pyproject-toml/>
- Python Packaging User Guide — Publishing with GitHub Actions: <https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/>
- PyPI Trusted Publishing: <https://docs.pypi.org/trusted-publishers/>
- npm Trusted Publishing: <https://docs.npmjs.com/trusted-publishers/>
- npm `package.json` reference: <https://docs.npmjs.com/cli/v11/configuring-npm/package-json/>
- TypeScript — Publishing declaration files: <https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html>
- PEP 561 — Distributing and Packaging Type Information: <https://peps.python.org/pep-0561/>
- GitHub Actions documentation: <https://docs.github.com/actions>
