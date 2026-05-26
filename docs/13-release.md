# 17. 브랜치와 태그 기반 릴리스 · 18. GitHub Actions와 Trusted Publishing · 19. 품질 게이트

## 17. 브랜치와 태그 기반 릴리스

### 17.1 기본 운영 흐름

```text
feature/*
  → beta 브랜치에 PR 또는 commit
  → CI 검증 성공
  → beta → main Pull Request 병합
  → main에 포함된 릴리스 commit에 vX.Y.Z 태그 push
  → publish workflow 실행
      ├─ Python target 존재 시 PyPI publish
      └─ npm target 존재 시 npm publish
```

### 17.2 이벤트별 정책

| 이벤트            | 수행 작업                                                      |         Production publish |
| ----------------- | -------------------------------------------------------------- | -------------------------: |
| `beta` push/PR    | lint, type check, unit/contract test, build, package dry-run   |                       금지 |
| `main` PR/push    | 동일 검증 및 release readiness 확인                            |                       금지 |
| `vX.Y.Z` tag push | main ancestry, stable SemVer, metadata version 검증 후 publish |                       허용 |
| manual dispatch   | 진단 또는 재검증 목적                                          | 별도 승인 정책 없이는 금지 |

### 17.3 태그와 version 검증

- production release tag는 stable version 형식 `vX.Y.Z`를 사용합니다.
- GitHub Actions의 tag trigger는 `v*`로 설정하고, workflow 내부에서 stable SemVer를 엄격히 확인합니다.
- tag가 가리키는 commit이 `main` history에 포함되지 않으면 배포를 실패시킵니다.
- 동기화 릴리스에서는 Python과 npm metadata version이 모두 tag version과 일치해야 합니다.
- 동일 version의 재게시가 어려운 registry 특성을 고려하여, 일부 배포 실패 시 복구 절차를 사전에 정합니다.

### 17.4 향후 prerelease 제공 시

현재 기본 정책에서 `beta` 브랜치는 검증 브랜치이며 registry prerelease를 의미하지 않습니다. 실제 prerelease가 필요해지는 경우 별도 tag와 channel 정책을 추가합니다.

| Registry | prerelease version 예 | channel                    |
| -------- | --------------------- | -------------------------- |
| npm      | `1.2.3-beta.1`        | `npm publish --tag beta`   |
| PyPI     | `1.2.3b1`             | prerelease version publish |

npm prerelease는 `latest` dist-tag가 의도치 않게 이동하지 않도록 `--tag beta`를 명시합니다.

---

## 18. GitHub Actions와 Trusted Publishing

### 18.1 기본 원칙

- production publish는 stable version tag push를 trigger로 합니다.
- PyPI와 npm publish 인증은 GitHub Actions OIDC 기반 Trusted Publishing을 우선합니다.
- 장기 저장 API token을 기본 배포 방식으로 설계하지 않습니다.
- release job에는 GitHub Environment를 사용하고 승인 정책을 설정하는 방식을 권장합니다.

### 18.2 PyPI

PyPI는 GitHub Actions와 Trusted Publishing을 연결할 수 있으며, publish job에는 `id-token: write` 권한이 필요합니다. PyPA 공식 가이드는 tagged commit push 기반 Python distribution 게시와 `pypa/gh-action-pypi-publish` 사용을 안내합니다.

필요 설정:

- PyPI project 또는 pending publisher에 GitHub repository 등록
- 정확한 workflow filename 등록
- GitHub Environment 이름 등록
- publish job에 `id-token: write`
- production environment에는 manual approval 적용 권장

### 18.3 npm

npm Trusted Publishing은 GitHub Actions의 OIDC token으로 publish를 수행합니다.

필요 설정:

- npm package settings에서 GitHub repository, workflow filename, 필요 시 environment 등록
- publish job에 `id-token: write`
- GitHub-hosted runner 사용
- release build에서 package-manager cache 비활성화
- trusted publishing 확인 후 필요 없는 legacy automation token 폐기 권장

주의 사항:

- npm package 하나에는 한 시점에 하나의 trusted publisher connection만 설정할 수 있습니다.
- trusted publishing으로 GitHub Actions 또는 GitLab CI/CD에서 게시하면 npm provenance attestation이 자동 생성됩니다.
- workflow filename과 `package.json`의 repository 정보는 npm 설정과 정확히 일치해야 합니다.

### 18.4 예제 workflow

복사 가능한 예제는 다음 파일에 있습니다.

- [`../examples/github-actions/ci.yml`](../examples/github-actions/ci.yml)
- [`../examples/github-actions/publish.yml`](../examples/github-actions/publish.yml)

---

## 19. 품질 게이트

### 19.1 Python SDK

```bash
python -m pip install -e ".[dev]"
ruff check .
ruff format --check .
mypy src tests
pytest -q
python -m build
python -m twine check dist/*
```

### 19.2 TypeScript SDK

```bash
npm ci
npm run lint --if-present
npm run typecheck
npm test
npm run build
npm pack --dry-run
```

### 19.3 복수 SDK

Python과 npm SDK를 동일 저장소에서 운영한다면 양쪽 품질 게이트를 모두 통과해야 하며 다음을 추가로 검증합니다.

- 동일 release tag에 대한 양쪽 package version 일치
- 공통 API contract에 대한 auth/error/pagination 의미의 일치
- registry별 Trusted Publisher 설정과 workflow identity 일치
