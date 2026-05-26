# 16. 패키징 기준

## 16.1 Python → PyPI

Python SDK는 `pyproject.toml`을 package metadata의 기준으로 사용합니다.

```toml
[build-system]
requires = ["hatchling>=1.27"]
build-backend = "hatchling.build"

[project]
name = "{package}"
version = "0.1.0"
description = "Python SDK for {Service} API"
readme = "README.md"
requires-python = ">=3.11"
license = "MIT"
license-files = ["LICENSE"]
dependencies = [
  "httpx>=0.27,<1",
]

[project.optional-dependencies]
dev = [
  "pytest>=8,<9",
  "pytest-asyncio>=0.24,<1",
  "pytest-cov>=5,<7",
  "ruff>=0.6,<1",
  "mypy>=1.11,<2",
  "build>=1.2,<2",
  "twine>=5,<7",
]

[tool.hatch.build.targets.wheel]
packages = ["src/{package}"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.mypy]
python_version = "3.11"
strict = true
files = ["src", "tests"]
```

**배포 전 확인**

- wheel과 sdist를 빌드합니다.
- `twine check`를 통과합니다.
- typed package라면 `py.typed`가 wheel에 포함되는지 검사합니다.
- package version이 release tag version과 일치하는지 확인합니다.

## 16.2 TypeScript / JavaScript → npm

npm SDK는 `package.json`을 package metadata의 기준으로 사용합니다.

**배포 전 확인**

- `npm ci`, test, build, typecheck를 수행합니다.
- `npm pack --dry-run`으로 게시될 파일 목록을 확인합니다.
- compiled JavaScript와 필요한 `.d.ts`가 포함되어야 합니다.
- `exports`, `types`, `files`, `repository`, version이 정확해야 합니다.
- package version이 release tag version과 일치해야 합니다.
