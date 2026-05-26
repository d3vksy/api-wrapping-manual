# GitHub Actions 예제

이 디렉터리의 YAML 파일은 API SDK 프로젝트에서 복사하여 사용하는 **예제 workflow**입니다. 이 매뉴얼 저장소 자체의 workflow가 아닙니다.

## 전제 구조

예제는 Python SDK와 TypeScript SDK를 같은 버전으로 함께 릴리스하는 monorepo를 기준으로 합니다.

```text
packages/
├── python/
│   ├── pyproject.toml
│   └── ...
└── typescript/
    ├── package.json
    ├── package-lock.json
    └── ...
```

단일 언어 SDK라면 관련 없는 job과 version 검증을 제거합니다.

## 적용 절차

1. 실제 SDK 저장소에 `.github/workflows/ci.yml`, `.github/workflows/publish.yml`로 복사합니다.
2. package 경로, 명령어, package 명칭, environment 명칭을 프로젝트에 맞게 수정합니다.
3. `beta`, `main` 브랜치에 required checks 및 branch protection을 설정합니다.
4. GitHub Environment `release`를 생성하고 production 배포 승인 규칙을 설정합니다.
5. PyPI와 npm에서 해당 repository, workflow filename, environment를 Trusted Publisher로 등록합니다.
6. `beta → main` 병합 후, `main` commit을 가리키는 `vX.Y.Z` tag를 push하여 게시합니다.

## 주의

- `beta` branch push는 검증만 수행하며 production package를 게시하지 않습니다.
- GitHub tag trigger는 `v*`로 받고, publish workflow 내부에서 stable SemVer와 `main` ancestry를 별도로 확인합니다.
- npm Trusted Publishing을 적용하는 release job에서는 package manager cache를 사용하지 않습니다.
- 실제 package가 npm private dependency를 설치해야 한다면, publish용 OIDC와 별도로 read-only installation credential 정책을 검토해야 합니다.
