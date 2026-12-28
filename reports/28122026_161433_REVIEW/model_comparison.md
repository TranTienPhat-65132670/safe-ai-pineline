# Model Comparison & Prompt Before/After Report
- Generated at: 2026-12-28T16:14:33

| Scenario      | Prompt Version | Model                 | Latency (ms) | Tokens | JSON Valid | Retries | QA Passed | Decision |
| ------------- | -------------- | --------------------- | ------------ | ------ | ---------- | ------- | --------- | -------- |
| custom_review | `review_v2`    | gemini-3.5-flash-lite | 3719.2       | 624    | PASS       | 0       | 0/9       | **Fix**  |
| custom_review | `review_v2`    | openai/gpt-oss-120b   | 1289.5       | 1058   | PASS       | 0       | 0/9       | **Fix**  |