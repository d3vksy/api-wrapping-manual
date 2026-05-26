# 15. 보안 검토

| 위험                            | 구현 기준                                              |
| ------------------------------- | ------------------------------------------------------ |
| credential 유출                 | redaction, secret-free examples, artifact 검사         |
| 무제한 resource consumption     | timeout, page/stream/concurrency limit                 |
| SSRF                            | arbitrary URL fetch 금지 또는 명시적 검증              |
| unsafe API response consumption | schema/content-type/size 검증                          |
| 중복 결제·중복 생성             | idempotency key 없는 unsafe retry 금지                 |
| supply-chain 위험               | dependency 검토, secret scanning, Trusted Publishing   |
| package 오게시                  | tag/version/main ancestry 검증, environment protection |
