---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.10"
locale: "zh-CN"
---
# Changelog

## [1.2.10]

### Changed

- 请求改发到 OpenRouter 正式版的 Decisions API `POST /api/v1/decisions`，不再使用 alpha 地址 `/api/alpha/decisions`。新地址接受相同的请求体，客户端和渠道配置都无需改动；渠道地址以 `/api/v1/decisions` 或 `/api/alpha/decisions` 结尾也照常可用。
- `jev-latest` 现在指向 Jev 1.16，额度预扣改按每百万输入 token 0.021 美元计算（原为 0.042 美元）。

### Removed

- 移除 `drex-max`（`nace-ai/drex-max`）和 `drex-max-finance`（`nace-ai/drex-max-finance`），OpenRouter 将于 2026-12-19 下架这两个模型。请求它们会由网关直接返回 400。`drex-max` 请改用 `drex-max-v2`；`drex-max-finance` 没有后继型号。1.2.9 版仍包含它们。
- 上游价格源现覆盖 55 个受支持模型。
