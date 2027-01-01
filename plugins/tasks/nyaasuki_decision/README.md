---
translations:
  zh-CN: README.zh-CN.md
---
# OpenRouter Decision

Answers typed questions about text, data or media with any decision model on OpenRouter, such as Jev, Liquid d1.2, Cloudflare Clef or Perplexity Decider. Clients switch models by changing `model` in the request body. The answers come back in the same response.

## Channel setup

- Choose the Task Plugin (61) channel type and bind the OpenRouter Decision plugin (key `nyaasuki_decision`).
- The key is an OpenRouter API key. See the [Decisions API reference](https://openrouter.ai/docs/api/api-reference/decisions/submit-a-decisions-request).
- Leave the API address empty to use `https://openrouter.ai`. An address ending in `/api` or `/api/v1` also works.
- Add the models you want to offer to the channel, by their New API names below. Model permissions and groups work as on any other channel.
- To use another New API gateway as the upstream, choose New API (60) and enter that gateway's address and one of its tokens. That gateway needs the OpenRouter Decision plugin too.

## Models and endpoints

| Endpoint | What it does |
| --- | --- |
| `POST /v1/systemone` | Sends a Decisions request to OpenRouter and returns its answers and usage. |
| `POST /nyaasuki_decision/v1/systemone` | The same, under the plugin key; only this plugin answers it. |

In New API each model is named by its OpenRouter ID without the vendor prefix: clients call `d1.2`, and the gateway shows and bills `d1.2`, while OpenRouter receives `liquid/d1.2`. The reply's `model` field also says `d1.2`.
The plugin serves 53 of the models that OpenRouter's catalog listed for the Decisions API on 2027-01-01:

| New API model | OpenRouter ID |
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

`cloudflare/clairic` is in the catalog but serves only the Extractions API, so the plugin leaves it out. OpenRouter retired `liquid/d1.2-ultra` on 2026-12-11, and version 1.2.4 removed it; use `d1.3-ultra`. `nace-ai/drex-v1.5` and `nace-ai/drex-v2.0` are left out because OpenRouter retired them on 2026-12-15; version 1.2.5 still lists them. `nace-ai/drex-max` and `nace-ai/drex-max-finance` are left out because OpenRouter retired them on 2026-12-19; use `drex-max-v2` in place of `drex-max` (`drex-max-finance` has no successor). Version 1.2.9 still lists them. `togethercomputer/tev1-4b-experimental` left the catalog by 2026-12-23, and version 1.2.13 removed it; it has no successor. `nvidia/nemotron-3.5-decision-8b:free` left the catalog by 2026-12-27, and version 1.2.14 removed it; the paid `nemotron-3.5-decision-8b` remains. `~perplexity/pplx-decider-flash-latest` and `perplexity/pplx-decider-flash-v1.2` are left out because OpenRouter retires them on 2026-12-28; use `pplx-decider-flash-latest:free` and `pplx-decider-flash-v1.3:free`. Version 1.2.13 still lists all three. `langchain/raven-1:free` left the catalog by 2027-01-01, and version 1.2.15 replaces it with the paid `raven-1`. OpenRouter lists `~perplexity/pplx-decider-latest:free`, `perplexity/pplx-decider-v1.3:free`, `~perplexity/pplx-decider-flash-latest:free` and `perplexity/pplx-decider-flash-v1.3:free` as expiring on 2027-01-08.

OpenRouter retired `liquid/d1` on 2026-11-20 and has since removed `liquid/d1.1` from the Decisions catalog. If you use `d1` or `d1.1`, replace it with `d1.2` in the channel model list and in client requests. If you use upstream price sync, import and apply the `d1.2` price.

A model outside this list, including a full OpenRouter ID such as `liquid/d1.2`, gets a 400 error from the gateway and never reaches OpenRouter.
The TypeSafe plugin also serves `POST /v1/systemone`. When both plugins are installed, each request goes to the plugin whose models include its `model`. Both declare `jev-latest`: a call for it goes to whichever channel serves it, so offer `jev-latest` on one of the two channels only, or call this plugin at `/nyaasuki_decision/v1/systemone`. The model-level price of `jev-latest` applies to both plugins; set a provider price for `nyaasuki_decision::jev-latest` to price this plugin's calls separately.

Questions use the types `choice`, `noul` and `score`. Jev also answers `box`. Which question types, media parts and `state` shapes a model accepts is up to that model; OpenRouter answers anything else with a 400.
Errors reach the client as `{"error": {"code", "message"}}`, as OpenRouter writes them. A 4xx error from OpenRouter keeps its status and message. Only the `error` object is passed on; since 1.2.1, fields OpenRouter puts beside it, such as the OpenRouter account's `user_id`, are dropped. A 5xx error keeps its status, and the gateway replaces the message with a generic one.
An answer can have the type `refusal` when the model declines a question.

## Billing

Each model has two price fields: "Input token unit price" and "Price per USD of OpenRouter cost". Use one of them in each model's expression.

- Billing by input tokens repeats OpenRouter's list price. For `d1.2` at 0.02 USD per million input tokens the expression is `tier("base", u("input_tokens") * 0.02 / 1000000)`. `decisions-fast` charges 0.001 USD per request: `tier("base", 0.001)`. Free models use `tier("base", 0)`.
- Billing by OpenRouter cost charges what OpenRouter reports in `usage.cost`, which includes per-request, web search, output token and image token fees: `tier("base", u("upstream_cost"))`. Multiply it for a markup, for example `tier("base", u("upstream_cost") * 1.2)`. On a BYOK OpenRouter key, `usage.cost` holds only OpenRouter's fee.

`gemini-decision-1`, `gemini-decision-2` and `gemini-decision-latest` charge web searches separately, `sage2` charges for output tokens, and `subq-snap-1.3` charges image tokens at twice its text price, so bill them by OpenRouter cost. Do the same for `raven-1`, which charges 0.00075 USD per request plus a token price that drops after the first 200,000 input tokens, and for `clef`: its providers charge different input prices, and the list price moves between them.
When the request arrives, the gateway reserves quota for the model's full context at list price. When OpenRouter answers, the gateway settles the charge on the usage OpenRouter reports.

### Price sync

The prices of all 53 models can come from New API's upstream price sync instead of being typed in. The repository publishes a price feed in the format of New API's `/api/ratio_config`, rebuilt from OpenRouter's catalog:

```text
https://raw.githubusercontent.com/nyaasuki/newapi-plugin/main/pricing/nyaasuki_decision.json
```

1. Open the price sync in New API's model pricing settings and select the OpenRouter Decision channel.
2. Set the channel's endpoint to custom and enter the feed address above.
3. Fetch, select the models to take, and apply.

The feed bills each model by input tokens at OpenRouter's list price, plus the per-request fee where there is one. The Gemini Decision models, `sage2` and `subq-snap-1.3` are billed at the OpenRouter cost, because only that includes their web searches, output tokens and image tokens. So are `raven-1`, whose token price drops after the first 200,000 input tokens, and `clef`, whose price depends on the provider that serves the request. On a BYOK OpenRouter key, set input token prices for these models yourself, because the reported cost then holds only OpenRouter's fee. Free models cost nothing. The prices are taken as they are; to add a markup, edit them after syncing.
The feed is rebuilt from OpenRouter's catalog every day, so syncing again picks up OpenRouter's price changes. A model that has left OpenRouter's catalog keeps its last price in the feed while it remains on the plugin's whitelist.
A gateway that reaches this one through a New API (60) channel can sync from it with the `pricing` endpoint.

## Example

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

## Limits

- The request takes the top-level fields `model`, `state`, `questions`, `assets`, `provider`, `session_id`, `trace` and `user`. A request with any other top-level field is rejected.
- The request must be JSON. Images go in `state` as `image_url` parts or in `assets` as base64.
- Every question needs an `instructions` string, `choice` and `score` questions included. Without it OpenRouter answers 422 `Invalid input` and names the field, such as `questions.team.instructions`.
