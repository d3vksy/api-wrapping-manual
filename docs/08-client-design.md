# 11. Public Client와 Resource 구조 · 12. 데이터 모델과 호환성

## 11. Public Client와 Resource 구조

### 11.1 Python 사용 형태 예

```python
from example_sdk import Client, AsyncClient

with Client(api_key="...") as client:
    user = client.users.get("usr_123")
    for item in client.search.iter_items(query="python"):
        print(item.id)
```

```python
async with AsyncClient(api_key="...") as client:
    user = await client.users.get("usr_123")
    async for item in client.search.aiter_items(query="python"):
        print(item.id)
```

### 11.2 TypeScript 사용 형태 예

```ts
import { Client } from "@scope/example-sdk";

const client = new Client({ apiKey: process.env.EXAMPLE_API_KEY! });
const user = await client.users.get("usr_123");

for await (const item of client.search.iterItems({ query: "typescript" })) {
	console.log(item.id);
}
```

### 11.3 Resource 규칙

- 클래스 또는 object namespace는 API domain별 그룹(`users`, `payments`, `search`)으로 분리합니다.
- 메서드 하나는 endpoint 또는 명확한 사용자 작업 하나를 나타냅니다.
- resource 구현은 transport, authentication, retry, 오류 변환 로직을 공유 계층에 위임합니다.
- "검색 결과 중 임의 하나 선택"과 같은 비즈니스 선택은 기본 endpoint method에 포함하지 않습니다.

---

## 12. 데이터 모델과 호환성

### 12.1 모델 설계

- 공개 요청/응답 모델에 타입을 제공합니다.
- optional, nullable, absent 가능 field를 구분합니다.
- timestamp timezone 처리, enum, decimal/money 표현을 일관되게 결정합니다.
- 금액 계산에 binary floating point를 기본값으로 사용하지 않습니다.
- 제공자가 응답에 새 field를 추가해도 불필요하게 기존 client가 실패하지 않도록 unknown-field 정책을 결정합니다.
- 요청 모델과 응답 모델은 분리합니다.

### 12.2 Raw Payload 접근

원본 payload 접근 기능은 선택적으로 제공할 수 있습니다. 제공하는 경우:

- debug 목적임을 명확히 문서화합니다.
- 문자열 표현 또는 log 출력에서 민감정보가 노출되지 않도록 합니다.
- raw payload 접근을 타입 안정성의 대체 수단으로 사용하지 않습니다.

### 12.3 호환성

| 변경                               | 일반적 version 영향                |
| ---------------------------------- | ---------------------------------- |
| 새 optional method 또는 field 추가 | minor                              |
| 오류 metadata 추가                 | minor, 단 기존 예외 계약 유지 필요 |
| 공개 method 삭제/rename            | major 또는 deprecation 선행        |
| 반환 타입의 의미 변경              | major                              |
| auth 방식의 강제 변경              | major 또는 migration 정책 필요     |
