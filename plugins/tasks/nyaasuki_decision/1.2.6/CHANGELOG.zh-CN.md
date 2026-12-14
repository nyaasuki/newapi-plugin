---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.6"
locale: "zh-CN"
---
# Changelog

## [1.2.6]

### Removed

- 移除 `drex-v1.5`（`nace-ai/drex-v1.5`）和 `drex-v2.0`（`nace-ai/drex-v2.0`），OpenRouter 将于 2026-12-15 下架这两个模型。请求它们会由网关直接返回 400。1.2.5 版仍包含它们。
- 上游价格源现覆盖 45 个受支持模型。
