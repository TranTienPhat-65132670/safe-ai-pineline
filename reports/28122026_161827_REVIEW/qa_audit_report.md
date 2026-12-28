# QA/QC Gate & AI Attribution Report
- Generated at: 2026-12-28T16:18:27

## 1. QA/QC Run Results (100% Runs Tracked)
| Run ID | Scenario      | Model                 | Prompt      | Syntax | Logic Tests | Decision   |
| ------ | ------------- | --------------------- | ----------- | ------ | ----------- | ---------- |
| RUN-01 | custom_review | gemini-3.5-flash-lite | `review_v2` | PASS   | 9/9         | **Accept** |
| RUN-02 | custom_review | openai/gpt-oss-120b   | `review_v2` | PASS   | 9/9         | **Accept** |

## 2. AI Attribution
| Tool / Model                               | Purpose                                           | Human Written / Reviewed Parts                                                                                                            |
| ------------------------------------------ | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| gemini-3.5-flash-lite, openai/gpt-oss-120b | Generate/Debug/Review Discount logic via Pipeline | Team designed guard/redact rules, versioned prompts, pure-Python JSON schema validator, Discount Test Oracle, CLI & peer-reviewed all PRs |