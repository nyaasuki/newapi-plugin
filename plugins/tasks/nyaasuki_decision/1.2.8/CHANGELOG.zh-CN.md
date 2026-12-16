---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.8"
locale: "zh-CN"
---
# Changelog

## [1.2.8]

### Added

- 新增 `d1.3`（`liquid/d1.3`），Liquid 的快速全模态决策模型，每百万输入 token 0.02 美元，上下文 65536 token。
- 新增 `gemini-decision-2`（`google/gemini-decision-2`），Gemini Decision 1 的后继型号；以及 `gemini-decision-latest`（`~google/gemini-decision-latest`），始终指向最新的 Gemini Decision 模型。两者均为每百万输入 token 0.10 美元，联网搜索每次另收 0.014 美元，上下文 262144 token。
- 新增 `nemotron-3.5-decision-8b`（`nvidia/nemotron-3.5-decision-8b`），每百万输入 token 0.042 美元，以及免费版 `nemotron-3.5-decision-8b:free`，上下文均为 131072 token。
- 上游价格源现覆盖 52 个受支持模型。两个新的 Gemini 模型与 `gemini-decision-1` 一样按 OpenRouter 实际费用计费。
