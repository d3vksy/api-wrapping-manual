# 6. 언어별 기본 기술 선택

## 6.1 Python / PyPI

| 항목           | 기본 선택                            |
| -------------- | ------------------------------------ |
| HTTP transport | `httpx.Client` / `httpx.AsyncClient` |
| 모델           | dataclass 또는 Pydantic v2           |
| metadata       | `pyproject.toml`                     |
| typing         | inline type hint + `py.typed`        |
| lint/format    | Ruff                                 |
| type check     | mypy strict 또는 pyright 중 하나     |
| test           | pytest + pytest-asyncio              |
| build          | `python -m build`                    |
| publish        | PyPI Trusted Publishing              |

HTTPX를 기본으로 하면 하나의 library에서 sync/async client, timeout, connection pooling, streaming 및 transport injection 패턴을 관리할 수 있습니다.

## 6.2 TypeScript / JavaScript / npm

신규 npm SDK는 TypeScript 구현을 기본값으로 권장합니다.

| 항목               | TypeScript 기본 선택                 |
| ------------------ | ------------------------------------ |
| HTTP transport     | 런타임 내장 `fetch` 기반 wrapper     |
| 모델               | exported `interface` / `type`        |
| runtime validation | 필요 시 승인된 schema validator 적용 |
| metadata           | `package.json`                       |
| module format      | ESM 기본                             |
| public entry point | `exports`, `types` 명시              |
| typing             | 빌드된 `.d.ts` 배포                  |
| type check         | `tsc --noEmit`                       |
| test               | Vitest 또는 Node test runner 중 하나 |
| build              | `tsc` 또는 승인된 bundler            |
| publish            | npm Trusted Publishing               |

**npm package 필수 기준**

- `package.json`에 `name`, `version`, `license`, `repository`, `files`, `exports`, `types`를 정확히 선언합니다.
- `"files"` allowlist를 통해 distribution artifact에 포함할 파일을 제한합니다.
- `.env`, credential, raw response recording, coverage, 내부 운영 자료를 publish 대상에 포함하지 않습니다.
- Node와 browser 모두를 지원한다고 문서화하려면 각 환경에서 테스트합니다.
- 브라우저 사용 예제에서 server-side API secret을 bundle에 포함시키는 방식은 안내하지 않습니다.

예시:

```json
{
	"name": "@scope/example-sdk",
	"version": "0.1.0",
	"type": "module",
	"files": ["dist"],
	"exports": {
		".": {
			"types": "./dist/index.d.ts",
			"import": "./dist/index.js"
		}
	},
	"types": "./dist/index.d.ts",
	"scripts": {
		"build": "tsc -p tsconfig.build.json",
		"typecheck": "tsc --noEmit",
		"test": "vitest run",
		"pack:check": "npm pack --dry-run"
	},
	"publishConfig": {
		"access": "public"
	}
}
```
