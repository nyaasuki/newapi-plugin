---
locale: zh-CN
---
# OpenRouter Decision

通过 OpenRouter 上的任意决策模型，就一段文字、数据或媒体回答带类型的问题，例如 Jev、Liquid d1.2、Cloudflare Clef、Perplexity Decider。客户端改请求体里的 `model` 就能切换模型，答案在同一个响应里返回。

## 渠道设置

- 渠道类型选任务插件 (61)，并绑定 OpenRouter Decision 插件（key 为 `nyaasuki_decision`）。
- 密钥填 OpenRouter 的 API Key，详见 [Decisions API 文档](https://openrouter.ai/docs/api/api-reference/decisions/submit-a-decisions-request)。
- API 地址留空时使用 `https://openrouter.ai`。地址末尾带 `/api` 或 `/api/v1` 也可以。
- 按下表的 New API 模型名，把要提供的模型加到渠道的模型列表里。模型权限和分组和其他渠道一样生效。
- 如果上游是另一台 New API 网关，渠道类型选 New API (60)，填写该网关的地址和它的令牌。上游网关也需要安装 OpenRouter Decision 插件。

## 模型与接口

| 接口 | 用途 |
| --- | --- |
| `POST /v1/systemone` | 把决策请求发给 OpenRouter，返回它的答案和用量。 |
| `POST /nyaasuki_decision/v1/systemone` | 同上，带插件 key 前缀，只会由本插件处理。 |

在 New API 里，每个模型的名称是去掉厂商前缀的 OpenRouter ID：客户端调用 `d1.2`，网关里显示和计费的也是 `d1.2`，发给 OpenRouter 的是 `liquid/d1.2`。响应里的 `model` 字段同样是 `d1.2`。
插件支持 OpenRouter 目录在 2027-01-01 列出的、可通过 Decisions API 调用的模型中的 53 个：

| New API 模型 | OpenRouter ID |
| --- | --- |
| `lingdt-decision-fast-1.0:free` | `antdigital/lingdt-decision-fast-1.0:free` |
| `bison-1` | `baseten/bison-1` |
| `elephant-1` | `baseten/elephant-1` |
| `groundhog-1` | `baseten/groundhog-1` |
| `joey-1` | `baseten/joey-1` |
| `mammoth-1` | `baseten/mammoth-1` |
| `celeris-1.1-decision` | `celeris/celeris-1.1-decision` |
| `clef` | `cloudflare/clef` |
| `clef-2` | `cloudflare/clef-2` |
| `clef-flash` | `cloudflare/clef-flash` |
| `clef-omni` | `cloudflare/clef-omni` |
| `gemini-decision-1` | `google/gemini-decision-1` |
| `gemini-decision-2` | `google/gemini-decision-2` |
| `gemini-decision-latest` | `~google/gemini-decision-latest` |
| `heygen-decision-1` | `heygen/heygen-decision-1` |
| `heygen-decision-1-turbo` | `heygen/heygen-decision-1-turbo` |
| `kev-4b` | `jaredpalmer/kev-4b` |
| `raven-1` | `langchain/raven-1` |
| `sage2` | `levanto/sage2` |
| `d1-latest` | `~liquid/d1-latest` |
| `d1-ultra` | `liquid/d1-ultra` |
| `d1-ultra-latest` | `~liquid/d1-ultra-latest` |
| `d1.2` | `liquid/d1.2` |
| `d1.3` | `liquid/d1.3` |
| `d1.3-ultra` | `liquid/d1.3-ultra` |
| `microsoft-decision-1` | `microsoft/microsoft-decision-1` |
| `microsoft-decision-1.1` | `microsoft/microsoft-decision-1.1` |
| `prism` | `morph/prism` |
| `reflex` | `morph/reflex` |
| `drex-max-v2` | `nace-ai/drex-max-v2` |
| `nemotron-3.5-decision-8b` | `nvidia/nemotron-3.5-decision-8b` |
| `gpt-6-luna-decisions` | `openai/gpt-6-luna-decisions` |
| `decisions-fast` | `parallel/decisions-fast` |
| `guardian-decider-latest` | `~perplexity/guardian-decider-latest` |
| `pplx-decider-flash-latest:free` | `~perplexity/pplx-decider-flash-latest:free` |
| `guardian-1-decider` | `perplexity/guardian-1-decider` |
| `pplx-decider-flash-v1.3:free` | `perplexity/pplx-decider-flash-v1.3:free` |
| `pplx-decider-latest` | `~perplexity/pplx-decider-latest` |
| `pplx-decider-latest:free` | `~perplexity/pplx-decider-latest:free` |
| `pplx-decider-v1.2` | `perplexity/pplx-decider-v1.2` |
| `pplx-decider-v1.3:free` | `perplexity/pplx-decider-v1.3:free` |
| `span-01` | `respan/span-01` |
| `span-01-lite` | `respan/span-01-lite` |
| `span-01-lite:free` | `respan/span-01-lite:free` |
| `span-02` | `respan/span-02` |
| `classify-1` | `scaledown/classify-1` |
| `subq-snap-1.3` | `subquadratic/subq-snap-1.3` |
| `jev-1.13` | `typesafe/jev-1.13` |
| `jev-1.14` | `typesafe/jev-1.14` |
| `jev-1.16` | `typesafe/jev-1.16` |
| `jev-latest` | `~typesafe/jev-latest` |
| `solar-decide` | `upstage/solar-decide` |
| `solar-decide-flash` | `upstage/solar-decide-flash` |

目录里的 `cloudflare/clairic` 只支持 Extractions API，插件不收录。`liquid/d1.2-ultra` 已于 2026-12-11 被 OpenRouter 下架，1.2.4 版起移除，请改用 `d1.3-ultra`。`nace-ai/drex-v1.5` 和 `nace-ai/drex-v2.0` 已于 2026-12-15 被 OpenRouter 下架，插件已提前移除（1.2.5 版仍包含）。`nace-ai/drex-max` 和 `nace-ai/drex-max-finance` 已于 2026-12-19 被 OpenRouter 下架，插件已提前移除（1.2.9 版仍包含）；`drex-max` 请改用 `drex-max-v2`，`drex-max-finance` 没有后继型号。`togethercomputer/tev1-4b-experimental` 截至 2026-12-23 已退出目录，1.2.13 版起移除，没有后继型号。`nvidia/nemotron-3.5-decision-8b:free` 截至 2026-12-27 已退出目录，1.2.14 版起移除，付费的 `nemotron-3.5-decision-8b` 仍可使用。`~perplexity/pplx-decider-flash-latest` 和 `perplexity/pplx-decider-flash-v1.2` 将于 2026-12-28 被 OpenRouter 下架，插件已提前移除，请改用 `pplx-decider-flash-latest:free` 和 `pplx-decider-flash-v1.3:free`。1.2.13 版仍包含这三个模型。`langchain/raven-1:free` 截至 2027-01-01 已退出目录，1.2.15 版起由收费的 `raven-1` 取代。OpenRouter 标注 `~perplexity/pplx-decider-latest:free`、`perplexity/pplx-decider-v1.3:free`、`~perplexity/pplx-decider-flash-latest:free` 和 `perplexity/pplx-decider-flash-v1.3:free` 将于 2027-01-08 下架。

OpenRouter 已于 2026-11-20 下架 `liquid/d1`，随后将 `liquid/d1.1` 移出 Decisions 目录。使用 `d1` 或 `d1.1` 的站点，请将渠道模型列表和客户端请求中的模型改为 `d1.2`。使用上游价格同步的站点请导入并应用 `d1.2` 的价格。

不在列表里的模型由网关直接返回 400 错误，不会发到 OpenRouter；直接传完整的 OpenRouter ID（例如 `liquid/d1.2`）也会被拒绝。
TypeSafe 插件也提供 `POST /v1/systemone`。两个插件都安装时，每个请求按 `model` 交给声明了该模型的插件。两者都声明了 `jev-latest`：调用它时由提供该模型的渠道决定走哪个插件，所以 `jev-latest` 只在其中一个渠道上开放，或者用 `/nyaasuki_decision/v1/systemone` 调用本插件。`jev-latest` 的模型级价格对两个插件都生效；要给本插件单独定价，请为 `nyaasuki_decision::jev-latest` 设置渠道插件价格。

问题类型有 `choice`、`noul` 和 `score`，Jev 还支持 `box`。每个模型接受哪些问题类型、媒体格式和 `state` 结构，以该模型自身能力为准；OpenRouter 对不支持的请求返回 400。
错误按 OpenRouter 的格式 `{"error": {"code", "message"}}` 返回给客户端。OpenRouter 的 4xx 错误保留原状态码和原始信息，只返回 `error` 对象：从 1.2.1 起，OpenRouter 放在它旁边的字段（例如 OpenRouter 账号的 `user_id`）会被去掉；5xx 错误保留状态码，信息由网关换成通用提示。
模型拒绝回答某个问题时，该答案的类型为 `refusal`。

## 计费

每个模型有两个价格字段：“输入 token 单价”和“每 1 美元 OpenRouter 费用（usage.cost）的价格”。每个模型的表达式选用其中一个。

- 按输入 token 计费，与 OpenRouter 标价一致。`d1.2` 每百万输入 token 0.02 美元，表达式为 `tier("base", u("input_tokens") * 0.02 / 1000000)`。`decisions-fast` 按次收费 0.001 美元：`tier("base", 0.001)`。免费模型用 `tier("base", 0)`。
- 按 OpenRouter 费用计费，收取 OpenRouter 在 `usage.cost` 里报告的金额，包含按次费用、联网搜索费用、输出 token 费用和图片 token 费用：`tier("base", u("upstream_cost"))`。需要加价时乘以倍率，例如 `tier("base", u("upstream_cost") * 1.2)`。使用 BYOK 的 OpenRouter Key 时，`usage.cost` 只包含 OpenRouter 的服务费。

`gemini-decision-1`、`gemini-decision-2` 和 `gemini-decision-latest` 的联网搜索单独收费，`sage2` 按输出 token 收费，`subq-snap-1.3` 的图片 token 单价是文字的两倍，建议按 OpenRouter 费用计费。`raven-1` 每次请求收 0.00075 美元，另按输入 token 收费，超过 200,000 token 的部分单价更低，也建议这样计费。`clef` 同样建议这样计费：各供应商的输入价不同，目录标价会在它们之间变动。
请求到达时，网关按该模型的完整上下文和标价预扣额度。OpenRouter 返回结果后，按它报告的用量结算。

### 价格同步

53 个模型的价格可以用 New API 的上游价格同步导入，不必逐个填写。本仓库按 OpenRouter 官方目录生成了一份价格源，格式与 New API 的 `/api/ratio_config` 相同：

```text
https://raw.githubusercontent.com/nyaasuki/newapi-plugin/main/pricing/nyaasuki_decision.json
```

1. 在 New API 的模型价格设置里打开上游价格同步，选择 OpenRouter Decision 渠道。
2. 把该渠道的接口设为 custom，填入上面的价格源地址。
3. 获取价格，勾选要采用的模型，然后应用。

价格源按 OpenRouter 标价对输入 token 计费，有按次费用的模型再加上按次费用。Gemini Decision 系列、`sage2` 和 `subq-snap-1.3` 按 OpenRouter 实际费用计费，因为只有这样才包含联网搜索、输出 token 和图片 token 费用。`raven-1` 超过 200,000 token 的部分单价更低，`clef` 的价格取决于处理请求的供应商，因此也按实际费用计费。使用 BYOK 的 OpenRouter Key 时，请自行为这些模型设置输入 token 单价，因为此时返回的费用只包含 OpenRouter 的服务费。免费模型不收费。同步时价格原样导入，需要加价的话，同步后再修改。
价格源每天按 OpenRouter 目录自动更新，再同步一次就能拿到 OpenRouter 的最新价格。仍在插件白名单中的下架模型会在价格源里保留最后一次的价格。
通过 New API (60) 渠道接入本站的下游网关，可以用 `pricing` 接口从本站同步价格。

## 示例

```bash
curl https://your-gateway.example.com/v1/systemone \
  -H "Authorization: Bearer sk-..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "d1.2",
    "state": {"ticket": "My checkout page shows a blank screen after I click Pay."},
    "questions": {
      "team": {"type": "choice", "instructions": "Which team should handle this ticket?", "criteria": {"payments": "Checkout or billing", "frontend": "Rendering", "account": "Login"}},
      "is_bug": {"type": "noul", "instructions": "Is the customer reporting a defect?"},
      "urgency": {"type": "score", "instructions": "How urgent is this ticket?", "criteria": ["Can wait", "This week", "Blocking revenue"]}
    }
  }'
```

## 限制

- 请求的顶层字段限于 `model`、`state`、`questions`、`assets`、`provider`、`session_id`、`trace` 和 `user`。带其他顶层字段的请求会被拒绝。
- 请求必须是 JSON。图片可以作为 `image_url` 放在 `state` 里，或以 base64 放在 `assets` 里。
- 每个问题都要写 `instructions`，`choice` 和 `score` 也不例外。缺少时 OpenRouter 返回 422 `Invalid input`，并指出缺的字段，例如 `questions.team.instructions`。
