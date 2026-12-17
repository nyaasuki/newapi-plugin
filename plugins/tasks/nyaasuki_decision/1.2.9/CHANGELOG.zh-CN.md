---
changelogVersion: 1
plugin: "nyaasuki_decision"
version: "1.2.9"
locale: "zh-CN"
---
# Changelog

## [1.2.9]

### Added

- 新增 `guardian-1-decider`（`perplexity/guardian-1-decider`），Perplexity 的网络安全决策模型；以及 `guardian-decider-latest`（`~perplexity/guardian-decider-latest`），始终指向最新的 Guardian Decider。两者均为每百万输入 token 0.02 美元，上下文 262144 token。
- 新增 `jev-1.16`（`typesafe/jev-1.16`），每百万输入 token 0.021 美元，上下文 262144 token。
- 新增 `raven-1:free`（`langchain/raven-1:free`），LangChain 的免费轨迹模型，上下文 5000000 token。
- 新增 `sage2`（`levanto/sage2`），每百万输入 token 0.10 美元、每百万输出 token 1 美元，上下文 32768 token。它是第一个按输出 token 收费的决策模型，因此上游价格源按 OpenRouter 实际费用为它计费。
- 上游价格源现覆盖 57 个受支持模型。
