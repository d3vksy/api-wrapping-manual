# 4. 대상 언어와 레지스트리 · 5. 권장 저장소 구조

## 4. 대상 언어와 레지스트리

### 4.1 지원 조합

| Target         | 구현 언어  | 배포 레지스트리 | 타입 제공 기준                   |
| -------------- | ---------- | --------------- | -------------------------------- |
| Python SDK     | Python     | PyPI            | inline typing + `py.typed`       |
| TypeScript SDK | TypeScript | npm             | `.d.ts` 포함                     |
| JavaScript SDK | JavaScript | npm             | JSDoc 또는 별도 declaration 정책 |

Python 구현을 npm package로 게시하거나 TypeScript/JavaScript 구현을 PyPI package로 게시하는 구조는 이 문서의 지원 대상이 아닙니다.

### 4.2 복수 SDK 운영 모드

같은 서비스에 대해 PyPI와 npm package를 모두 제공하는 경우, 릴리스 정책을 먼저 선택합니다.

| 모드          | 태그 예                       | 사용 조건                               | 배포                 |
| ------------- | ----------------------------- | --------------------------------------- | -------------------- |
| 동기화 릴리스 | `v1.2.3`                      | 양쪽 SDK가 동일 API version을 함께 지원 | PyPI와 npm 동시 배포 |
| 독립 릴리스   | `python-v1.2.3`, `npm-v1.4.0` | 언어별 릴리스 주기가 다름               | 해당 package만 배포  |

초기 운영에서는 API 변경 추적과 문서 일관성이 쉬운 **동기화 릴리스**를 기본 선택으로 권장합니다.

---

## 5. 권장 저장소 구조

### 5.1 Python SDK 단일 저장소

```text
repository/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── pyproject.toml
├── src/
│   └── {package}/
│       ├── __init__.py
│       ├── py.typed
│       ├── _config.py
│       ├── _auth.py
│       ├── _transport.py
│       ├── _client.py
│       ├── _async_client.py
│       ├── _exceptions.py
│       ├── _models.py
│       ├── _pagination.py
│       └── resources/
└── tests/
    ├── unit/
    ├── contract/
    ├── integration/
    └── fixtures/
```

### 5.2 TypeScript SDK 단일 저장소

```text
repository/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.build.json
├── src/
│   ├── index.ts
│   ├── config.ts
│   ├── auth.ts
│   ├── transport.ts
│   ├── client.ts
│   ├── errors.ts
│   ├── models.ts
│   ├── pagination.ts
│   └── resources/
└── tests/
```

### 5.3 Python + npm SDK 동시 제공 저장소

```text
repository/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── docs/
│   └── api-contract-notes.md
├── packages/
│   ├── python/
│   │   ├── pyproject.toml
│   │   ├── src/{package}/
│   │   └── tests/
│   └── typescript/
│       ├── package.json
│       ├── package-lock.json
│       ├── tsconfig.build.json
│       ├── src/
│       └── tests/
└── .github/workflows/
    ├── ci.yml
    └── publish.yml
```

### 5.4 공개 API 경계

- Python에서는 사용자가 import해야 하는 `Client`, `AsyncClient`, 공개 모델, 공개 예외만 package root에서 export합니다.
- Python의 `_` 접두어 모듈은 내부 구현으로 취급합니다.
- npm package는 `package.json`의 `exports`에 노출한 경로만 공개 API로 취급합니다.
- 비공개 경로를 README 예제나 사용자 문서에서 직접 import하도록 안내하지 않습니다.
- 공개 API를 제거하거나 rename할 때에는 deprecation 기간, changelog, migration note를 제공합니다.
