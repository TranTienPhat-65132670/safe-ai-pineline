# Model Comparison & Prompt Before/After Report
- Generated at: 2026-12-28T16:18:27

| Scenario      | Prompt Version | Model                 | Latency (ms) | Tokens | JSON Valid | Retries | QA Passed | Decision   |
| ------------- | -------------- | --------------------- | ------------ | ------ | ---------- | ------- | --------- | ---------- |
| custom_review | `review_v2`    | gemini-3.5-flash-lite | 1895.5       | 839    | PASS       | 0       | 9/9       | **Accept** |
| custom_review | `review_v2`    | openai/gpt-oss-120b   | 1792.7       | 1425   | PASS       | 0       | 9/9       | **Accept** |