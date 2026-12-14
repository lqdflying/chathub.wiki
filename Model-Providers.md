# Model Providers

ChatHub's documentation focuses on providers that match the extended model bank (GPT / Claude / Gemini / Kimi / MiniMax / DeepSeek / Zhipu / Xiaomi MiMo / StepFun), plus the two common self-hosted patterns: OpenAI-compatible gateways and Ollama.

Knowledge Base embeddings are configured independently from these chat/LLM
providers. ChatHub does not reuse a chat API key or selected chat model for
RAG. See [Knowledge Base and RAG](Knowledge-Base-and-RAG).

Background conversation generation uses these **server** keys (container env or
Settings vault). Ollama and other local daemons reachable from the Docker host
count as server-reachable. A Settings “fetch on client” provider without a
server key still sends, but that reply stays in the connected tab. See
[Background Conversation Generation](Background-Conversation-Generation).

A base URL saved in Settings is called only with a key saved in Settings. It is never called with the server `{PROVIDER}_API_KEY`.

For the complete list of supported providers, flags, and optional URLs, see [`src/envs/llm.ts`](https://github.com/lqdflying/chathub/blob/main/src/envs/llm.ts).

## Phone and tablet

On a phone or tablet, Settings → AI Service Provider opens the provider list, then a provider page. The header back control and the left-edge swipe return to that list. One more back returns to the main Settings page. An address opened directly stays in Settings and shows the list.

## Conventions

- Setting a provider's `*_API_KEY` enables that integration.
- `ENABLED_OPENAI=0` disables the built-in OpenAI path even if `OPENAI_API_KEY` is present.
- `ENABLED_OLLAMA=0` hides Ollama from server-side discovery.
- The **?** next to a native provider title on Settings opens that vendor's official website. OpenAI Compatible and Anthropic Compatible have no icon.

## Balance & usage

Settings → a built-in provider shows a **Balance & usage** card under the API key form for DeepSeek, Moonshot, Zhipu, MiniMax, StepFun, OpenAI, Anthropic, and xAI. OpenAI Image, OpenAI-compatible, Anthropic-compatible, and custom providers do not show it.

DeepSeek and Moonshot show account balance from the chat API key on that page. Zhipu and MiniMax show coding-plan quota from that same key, and the card is marked unofficial. StepFun shows the Step Plan name and this month's remaining Credits from that same key. A key with no plan quota or no Step Plan says so instead of showing a balance. Moonshot on `api.kimi.com` reads Kimi Code quota and is also marked unofficial.

OpenAI and Anthropic do not use the chat API key for this card. Paste an admin key on the card to see this month's spend. Anthropic also shows the last 7 days of tokens, the prompt cache hit rate, and an estimate of what caching saved. There is no remaining-credit figure. On the first day of the UTC month, Anthropic has no closed day in that month yet, so the card shows $0.00 instead of an error. xAI uses a management key and shows prepaid balance. A team-scoped management key can leave Team ID empty. An organization-scoped key needs the Team ID before the key is saved. The admin key is stored encrypted on the server and is not sent back to the browser.

ChatGPT Codex meters on the OpenAI page, and SuperGrok meters on the xAI page, are separate. See [ChatGPT Codex Subscription](ChatGPT-Codex-Subscription) and [xAI / Grok](xAI-Grok).

The check runs on the ChatHub server. A user's endpoint that points at a private, loopback, or link-local address is not queried. Set `ENABLE_PROVIDER_USAGE_SERVER_KEYS=1` only if every signed-in user should see the operator balance when they have no key of their own. A user's saved endpoint is not called with that server key. Admin env keys and the switch are listed in [Docker Deployment and Upgrades](Docker-Deployment-and-Upgrades#balance--usage).

## OpenAI (GPT series)

```env
OPENAI_API_KEY=sk-...
```

Built-in cards are 2026 GPT-6.3 Astra (`gpt-6.3-astra`), GPT-6.2 Astra (`gpt-6.2-astra`), GPT-6 Astra (`gpt-6-astra`), GPT-6.1 Sol (`gpt-6.1-sol`), GPT-5.2+ / 5.4 / 5.5 / GPT-5.6 (`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`), plus `gpt-image-2` (current Images API), `gpt-image-1.5` (until 1 Dec 2026), `gpt-audio-1.5`, `gpt-realtime-1.5` / `gpt-realtime-2.1`, and `gpt-transcribe`. GPT-6.3 Astra defaults to 872,000 context tokens for both API key and ChatGPT / Codex sign-in. Saved OpenAI context windows take precedence. Chat default is `gpt-5.6-sol`. Connectivity Check uses `gpt-5.6-luna`. Pre-2026 chat/image ids (GPT-4o, GPT-5.0/5.1, DALL·E, `gpt-image-1`, Whisper) are not in the picker; a saved agent id still goes to OpenAI.

**Utility exceptions** (still official APIs with no 2026 replacement): embeddings `text-embedding-3-small` (Knowledge Base default) and `text-embedding-3-large`; TTS `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`.

GPT-6.3 Astra and GPT-6.2 Astra use `low` / `medium` / `high` / `xhigh` / `max` (unset, `none`, and `minimal` send `xhigh`; official `none` is HTTP 400). GPT-6 Astra reasoning effort is `low` / `medium` / `high` / `xhigh` / `max` (unset and unsupported values, including `none`, send `high`; official `none` is HTTP 400). GPT-6.1 Sol uses the same set; unset, `none`, and `minimal` send `xhigh` (OpenAI's default is `medium`). Native OpenAI automatically sends GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Astra, and GPT-6.1 Sol **tool** chats (function/MCP tools, or a turn that already contains tool calls/results) to the Responses API; tool-free chats stay on Chat Completions. Group supervisors and other `generateObject()` tool selection for those native models use Responses on the same rule. Official OpenAI documents that GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Astra, and GPT-6.1 Sol tool calling requires Responses, and native OpenAI has no Responses radio. GPT-5.6 Sol reasoning effort is `high` / `xhigh` / `max` (quality floor `high`). GPT-5.6 Terra/Luna use `none` / `low` / `medium` / `high` / `xhigh` / `max` (default `medium`). GPT-5.5 family is `high` / `xhigh`. Official: [Models](https://developers.openai.com/api/docs/models), [GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra), [GPT-6 Astra](https://developers.openai.com/api/docs/models/gpt-6-astra), [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol), [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model), [Deprecations](https://developers.openai.com/api/docs/deprecations).

You can also sign in with ChatGPT on this page to pay **chat** from a Plus/Pro Codex quota. ChatGPT must allow device-code login first. The API key fields stay. After sign-in the card shows 5-hour and weekly remaining when ChatGPT reports those windows. Images, speech, embeddings, Knowledge Base, and group-supervisor structured calls still use a Platform key. Procedure and limits: [ChatGPT Codex Subscription](ChatGPT-Codex-Subscription).

## OpenAI Image

```env
OPENAIIMAGE_API_KEY=sk-...
# Optional custom Images API base URL:
# OPENAIIMAGE_PROXY_URL=https://api.openai.com/v1
```

OpenAI Image (`openaiimage`) is a managed image provider with the fixed catalog `gpt-image-2`. Setting `OPENAIIMAGE_API_KEY` enables it; `OPENAIIMAGE_PROXY_URL` defaults to `https://api.openai.com/v1`. The catalog cannot be edited or fetched, and Connectivity Check is unavailable.

Credentials are server-only. Users cannot enter an API key or base URL for this provider, and browser-supplied values are ignored. Requests never fall back to `OPENAI_API_KEY` or `OPENAICOMPATIBLE_*`. Select **OpenAI Image** in Image Settings after configuring the container environment. Native OpenAI remains the default Image provider.

## Anthropic (Claude)

```env
ANTHROPIC_API_KEY=sk-ant-...
```

Built-in chat cards follow Anthropic's current lineup: `claude-fable-5-1`, `claude-opus-5-5`, `claude-sonnet-5-5`, and `claude-haiku-5-5`, all enabled. Connectivity Check uses `claude-sonnet-5-5`.

- **Thinking:** Fable 5.1, Opus 5.5, and Sonnet 5.5 always think, so their gear panel has prompt caching and reasoning intensity but no thinking switch. Haiku 5.5 keeps the thinking switch.
- **Reasoning intensity left unset:** Opus 5.5 and Haiku 5.5 run at `medium`, which is Anthropic's default for them. Every other Claude card runs at `high`.
- **Legacy models:** Opus 5, Sonnet 5, Opus 4.8 / 4.7 / 4.6, Sonnet 4.6, and pre-2026 ids (Haiku 4.5, Claude 3.x) are not in the picker. An assistant that already uses Opus 5, Sonnet 5, Opus 4.8 / 4.7 / 4.6, or Sonnet 4.6 keeps its plugins, image input, context window, gear options, and cost display until Anthropic retires the model. Pre-2026 ids keep only their output limit. Switch these assistants to a current model in the assistant's model picker.
- **Built-in web search:** the "Use the model's built-in search engine" toggle in the search panel is ON by default for Claude, so turning on Smart Online Search uses Anthropic's server-side web search. Switch the toggle OFF to use ChatHub's own web browsing instead. The Anthropic-compatible provider keeps the toggle OFF by default.
- **Haiku 5.5 cost:** when a request's prompt (new input plus cache reads and writes) is over 100K tokens, the cost display uses Anthropic's higher Haiku 5.5 rates for the whole request.
- **Earlier reasoning in long chats and tool turns:** Fable 5.1 and the 5.5 models only accept earlier thinking while everything before it is unchanged. ChatHub trims and compresses history, so it asks Anthropic to drop any earlier thinking that no longer matches instead of failing the request. The model then answers that turn without the dropped reasoning, which can use more output tokens. Through **Anthropic Compatible**, and on Haiku 5.5 with thinking off, ChatHub does not send earlier thinking for these models at all.

Official: [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview), [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations).

## Google (Gemini)

```env
GOOGLE_API_KEY=...
```

Built-in chat cards are 2026 Gemini 3.x Flash / Lite (`gemini-3.8-flash` through `gemini-3.1-flash-lite`), `gemini-3.1-pro-preview`, and native image ids (`gemini-3.1-flash-image`, `gemini-3-pro-image`, `gemini-3.1-flash-lite-image`). Connectivity Check uses `gemini-3.5-flash-lite`. Gemini 2.x, Gemma, Imagen 4, and 2025-12 Gemini 3 preview ids are not in the picker. Flash/Lite intro vs standard tariffs through 2026-12-31 are omitted from the cards (do not invent an average). Official: [Gemini models](https://ai.google.dev/gemini-api/docs/models).

## Azure OpenAI / Azure AI (Foundry)

Azure OpenAI and Azure AI share the 2026 Foundry GPT-5.x list: `gpt-5.6-sol` / `terra` / `luna`, `gpt-5.5`, `gpt-5.4` / Pro / mini / nano, plus image `gpt-image-2`. `gpt-5.2` is not shipped (Foundry version date 2025-12-11). Azure subscription tariffs are omitted from the cards. Deployment names default to the model id.

Azure adapters send Chat Completions. Microsoft documents that GPT-5.6 supports Chat Completions and function tools, but not both unless `reasoning_effort` is `none`; Responses is the recommended tool path. ChatHub therefore **forces `reasoning_effort: none` on GPT-5.6 tool chats**, including when the Azure deployment name differs from the catalog id. Tool-free GPT-5.6 chats keep the selected effort (including Sol’s quality floor). This trades away reasoning quality on tool turns. Official: [Models sold by Azure](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure), [Tool calling with reasoning models](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning#tool-calling-with-reasoning-models).

## Moonshot (Kimi K2.x and related)

```env
MOONSHOT_API_KEY=...
# Optional custom HTTP endpoint:
# MOONSHOT_PROXY_URL=https://your-host/v1
# Optional troubleshooting:
# DEBUG_MOONSHOT_CHAT_COMPLETION=1
```

If a Moonshot provider base URL is saved in user/provider settings, that request value overrides `MOONSHOT_PROXY_URL`. That saved URL needs a Moonshot key saved in Settings and is never called with the server key. Otherwise the server uses `MOONSHOT_PROXY_URL` before falling back to `https://api.moonshot.cn/v1`.

The built-in model bank includes Kimi K3, K2.6, K2.7 Code, and K2.7 Code Highspeed. K2.5 and `moonshot-v1*` were discontinued 31 Aug 2026 and are not shipped. Connectivity Check uses `kimi-k2.6` (K3 always sends `reasoning_effort: max` and cannot disable thinking for a cheap probe). Fetched Moonshot models are normalized through Moonshot-specific capability rules so K2.7 Code (and Highspeed) is detected as reasoning, function-calling, image, and video capable. K2.7 Code uses native forced thinking/preserved reasoning, so ChatHub does not expose an on/off thinking toggle for it. Leftover fetched `kimi-k2.5` still gets the Enable Deep Thinking toggle.

Before a Moonshot/OpenAI-compatible request is sent, ChatHub repairs historical
assistant/tool blocks by assistant occurrence. Repeated Kimi `tool_call_id`
values in later turns remain valid because results are matched by `parentId`
first and by a per-ID legacy queue only when parent metadata is unavailable.
Every retained assistant tool call receives one distinct, immediately following
tool result; orphaned or unanswered historical entries are safely removed.

## MiniMax

```env
MINIMAX_API_KEY=...
# Optional custom HTTP endpoint:
# MINIMAX_PROXY_URL=https://...
# Optional troubleshooting:
# DEBUG_MINIMAX_CHAT_COMPLETION=1
```

MiniMax defaults to `MiniMax-M3` for connection checks and supports provider model fetching. Built-in cards: M4, M3, M2.7 / M2.7 Highspeed, M2.5 / M2.5 Highspeed, M2-Her. M2.1* and M2-Stable (2025) are not shipped. Fetched MiniMax M-series models are normalized so `MiniMax-M4` and `MiniMax-M3` get reasoning, tool-call, image, and video capabilities. M4 has no `reasoning_split` toggle because MiniMax rejects `false`; other M-series cards expose the documented control.

**Connectivity Check** sends `thinking: { type: "disabled" }` for MiniMax-M3 (thinking is on by default when omitted), `stream: false`, and does **not** force `reasoning_split: false`. MiniMax-M4 always thinks and rejects `disabled`, so its check omits `thinking`. `reasoning_split` only changes where thinking appears in the response; it does not turn thinking off, and M4 rejects `reasoning_split: false`. Check asks ChatHub for **JSON**, not a chat-style event stream, so iPhone Safari can read a normal response body. The one-message probe is also proven under MiniMax's context budget without starting the browser tokenizer worker, which may be unavailable in a mobile Safari tab or installed web app. A successful MiniMax completion counts as connected when it contains answer text, reasoning, or a completed JSON choice with MiniMax status zero. Chat itself still streams. The Check button must still show pass or fail after the spinner. If an empty-response failure remains, **Show Details** reports the canary client version, browser/server request path, response types and lengths, finish reason, MiniMax status, or a content-free pre-transport failure class without displaying or logging the model's answer. If the new fields are absent after an upgrade, fully close and reopen the mobile tab or installed web app so it loads the current client bundle. M2.x models cannot disable thinking per MiniMax docs.

Attaching an image or video is supported. MiniMax does not accept OpenAI's `image_url.detail: auto` (HTTP 400, error `2013`). ChatHub strips that field and keeps MiniMax's documented values (`low`, `default`, `high`). Text-only MiniMax is unchanged. Official schema: [MiniMax Chat Completions](https://platform.minimax.io/docs/api-reference/text-chat-openai).

## DeepSeek

```env
DEEPSEEK_API_KEY=...
# Optional troubleshooting:
# DEBUG_DEEPSEEK_CHAT_COMPLETION=1
```

The built-in DeepSeek list is `deepseek-flash` and `deepseek-v4-pro`. `deepseek-flash` has native image input (JPEG, PNG, GIF, WebP via Chat Completions `image_url`). Fetched DeepSeek ids are normalized as reasoning and function-calling capable; ids containing `flash` or `vision` also get image input. The model gear exposes the reasoning toggle plus `reasoning_effort` on both cards. ChatHub omits a fixed cost estimate for `deepseek-flash` because DeepSeek publishes separate peak and off-peak rates ([pricing](https://api-docs.deepseek.com/quick_start/pricing)). Retired ids `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` still route upstream to `deepseek-flash`. Saved History Compress, title, translation, or assistant-memory selections on those ids keep the Flash 1M window and thinking-off simple-completion contract; they stay off the picker. Official: [Vision](https://api-docs.deepseek.com/guides/vision), [Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing).

Built-in web search is available on `deepseek-flash` and `deepseek-v4-pro` through the "Use the model's built-in search engine" toggle in the search panel. The toggle is ON by default for DeepSeek, so turning on Smart Online Search uses DeepSeek's search; switch the toggle OFF to use ChatHub's own web browsing instead. When the toggle is ON, ChatHub sends that turn to DeepSeek's Anthropic-compatible endpoint (`https://api.deepseek.com/anthropic`) with the `web_search_20250305` tool, and DeepSeek runs the search on its servers. Turns with the toggle OFF stay on Chat Completions and use ChatHub's own web browsing when search is on. A custom proxy URL must also serve `/anthropic/v1/messages`, or search turns fail. DeepSeek bills each successful search at $0.75 per 1,000 on top of model tokens, and the search results add input tokens (about 8k–16k per search in testing). ChatHub's usage and cost display include those search-result tokens but not the search fee. Search answers do not show a citation list; source URLs appear inline in the answer text. `ANTHROPIC_MAX_USES` caps searches per turn. To log search turns, set `DEBUG_ANTHROPIC_CHAT_COMPLETION=1`; `DEBUG_DEEPSEEK_CHAT_COMPLETION` does not cover them. Official: [Anthropic API](https://api-docs.deepseek.com/guides/anthropic_api), [Search & Fetch pricing](https://api-docs.deepseek.com/guides/search/).

## Zhipu (智谱 / GLM)

```env
ZHIPU_API_KEY=...
# Optional custom HTTP endpoint (defaults to the China API):
# ZHIPU_PROXY_URL=https://open.bigmodel.cn/api/paas/v4
# International endpoint:
# ZHIPU_PROXY_URL=https://api.z.ai/api/paas/v4/
# Optional troubleshooting:
# DEBUG_ZHIPU_CHAT_COMPLETION=1
```

The built-in model bank ships 7 GLM-5.x cards: `glm-5.3` (enabled flagship, text-only, 1M-token context), `glm-5.3-flash` (enabled native multimodal: image, video, and file), `glm-5.2` (also enabled; Connectivity Check still uses this id), plus `glm-5.1`, `glm-5`, `glm-5-turbo`, and the multimodal `glm-5v-turbo`. GLM-4.7 / 4.6 / 4.5 are not in the picker. Per the Zhipu API reference, GLM-5.3/5.3-Flash/5.2/5.1/5/5-turbo support 128K (131,072) max output; the shipped `maxOutput` values match. Fetched leftover `glm-4.7*` ids still force thinking at runtime. Fetched Zhipu models are normalized so reasoning-capable GLM ids are detected as reasoning and function-calling.

The model gear exposes up to three toggles, gated by what each model actually supports:

- **Enable Deep Thinking (GLM)** — on supported models (`glm-5.2` and older disable-capable GLM-5.x), toggles thinking on/off. **`glm-5.3` and `glm-5.3-flash` do not expose this toggle** because Zhipu forces thinking (GLM-5.3 rejects `thinking.type: "disabled"`). Leftover fetched `glm-4.7*` also force thinking. Wire detail: thinking ON sends **no** `thinking` field at all (the official API defaults `thinking.type` to `"enabled"`, so omitting is identical), while OFF sends `thinking.type: "disabled"` on models that allow it. Omitting the enabled form also avoids HTTP 400s from some OpenAI-compatible GLM gateways (LiteLLM → vLLM) that reject the literal `type: "enabled"`.
- **Reasoning Effort (`reasoning_effort`)** — `glm-5.2` and above. On `glm-5.2`: `Max` (deep, default), `High` (enhanced), or `Skip` (bypass thinking, mapped to API `none` — the equivalent `minimal` value is rejected by some gateways); only effective when Deep Thinking is on. On `glm-5.3` / `glm-5.3-flash`: `Low`, `High`, or `Max` (vendor default `max`); thinking cannot be skipped. Title, translation, History Compress, and assistant-memory completions send `reasoning_effort: low` for those ids so forced thinking does not run at `max` against a bounded output budget.
- **Preserve Historical Thinking (Preserved Thinking)** — sends `thinking.clear_thinking: false` (in the gateway-safe type-less form, without an explicit `type`). Default off (Zhipu strips historical `reasoning_content` from context to lower cost). Turning it on replays prior `reasoning_content` unmodified for multi-turn reasoning continuity; this increases context length and cost. On models with a Deep Thinking toggle, Preserved Thinking requires Deep Thinking to be on. On forced-thinking models (`glm-5.3`, `glm-5.3-flash`, leftover `glm-4.7*`), Preserved Thinking is always available since thinking is always on.

Built-in web search (`web_search` tool) is available on the shipped text models (`glm-5.3`, `glm-5.2`, `glm-5.1`, `glm-5`, `glm-5-turbo`) via the "Use the model's built-in search engine" toggle in the search panel; `glm-5.3-flash` and `glm-5v-turbo` do not expose it (the Vision request schema has no `web_search` tool). When the toggle is ON, the runtime injects `{ type: "web_search", web_search: { search_engine: "search_pro_jina", enable: true } }` into the `tools` array.

Important GLM constraints enforced by the runtime:

- Built-in web search and JSON mode no longer disable thinking. The thinking field is omitted (stays enabled), which keeps the request body byte-stable so implicit prefix caching keeps working. The earlier "thinking + search/JSON are mutually exclusive" guard was never documented by Zhipu and is treated as unproven.
- `tool_choice` is coerced to `auto`; Zhipu rejects `none`, `required`, and specific-function selection.
- When `temperature` is `0`, the runtime sends `do_sample: false` (greedy) and omits sampling params.
- `tool_stream` is never sent. Some gateway backends reject it with HTTP 400, so tool-call arguments arrive as one chunk instead of being incrementally streamed (on native Zhipu too).
- Connectivity Check still uses `glm-5.2` and sends `thinking.type: "disabled"` on that id. For `glm-5.3*` the check omits `thinking` and sends `reasoning_effort: low`.

## Xiaomi MiMo

```env
MIMO_API_KEY=...
# Optional custom HTTP endpoint (pay-as-you-go default):
# MIMO_PROXY_URL=https://api.xiaomimimo.com/v1
# Token Plan (China) uses a `tp-...` key and a different host:
# MIMO_PROXY_URL=https://token-plan-cn.xiaomimimo.com/v1
# Optional troubleshooting:
# DEBUG_MIMO_CHAT_COMPLETION=1
```

Xiaomi MiMo is a first-class OpenAI Chat Completions provider (`id: mimo`). The default base URL is `https://api.xiaomimimo.com/v1`. Auth is `Authorization: Bearer $MIMO_API_KEY` (the platform also accepts `api-key`; ChatHub uses Bearer). Settings → Provider can override the base URL; `MIMO_PROXY_URL` is the server fallback for Token Plan or a custom gateway.

Built-in cards:

- `mimo-v2.6-pro` — full-modal (image / audio / video / text), 1M context, 131,072 max output, function calling, structured output, deep thinking
- `mimo-v2.6-flash` — same full-modal capabilities, lower pay-as-you-go rate
- `mimo-v2.6-pro-ultraspeed` — same capabilities as V2.6 Pro, up to 20× output speed, pay-as-you-go rates 10× V2.6 Pro
- `mimo-v2.5-pro` — text only; Xiaomi removes this id at 2026-10-21 10:00 UTC+8
- `mimo-v2.5` — omni (image / audio / video / text); same sunset as V2.5 Pro

Pricing in the model bank uses the overseas USD pay-as-you-go rates. Domestic CNY rates are on the [official price page](https://mimo.mi.com/docs/zh-CN/price/pay-as-you-go). V2 ids (`mimo-v2-pro`, `omni`, `flash`, `tts`) were deprecated on 2026-06-30 and are not shipped.

The vendor defaults **thinking on**. ChatHub’s gear toggle **Enable Deep Thinking (MiMo)** maps to `thinking: { type: "enabled" | "disabled" }`. Off (ChatHub default) sends `disabled` so replies stay short. When thinking is on, ChatHub omits `temperature` and `top_p` (the API forces `1.0` / `0.95`); `frequency_penalty` and `presence_penalty` are still sent. Official max-token field is `max_completion_tokens` (ChatHub maps `max_tokens` to it). `tool_choice` is coerced to `auto`.

Native web search is **opt-in on pay-as-you-go** (`https://api.xiaomimimo.com/v1`). First activate the [Web Search Plugin](https://platform.xiaomimimo.com/#/console/plugin) in Xiaomi’s console ([setup](https://mimo.mi.com/docs/en-US/quick-start/usage-guide/text-generation/tool-calling/web-search)); ChatHub’s toggle has nothing to call until that plugin is on. Then turn on “Use the model's built-in search engine” in the search panel. The runtime appends `{ type: "web_search" }` to `tools`. ChatHub does not send `force_search` (the model decides). Search is billed separately from model tokens (China ¥16 / 1K requests, overseas $5 / 1K; one round can fire several keyword calls). Thinking stays on if you also enabled it; Xiaomi’s FAQ recommends turning thinking off with search/tools, but the API still allows both.

**Token Plan** (`token-plan-cn.xiaomimimo.com` / `token-plan-ams.xiaomimimo.com`) does **not** send `{ type: "web_search" }` (Token Plan returns `400` `webSearchEnabled is false` until the Xiaomi plugin is enabled). ChatHub **keeps ChatHub web browsing / MCP search** on Token Plan even if the native-search toggle was previously on. The search panel hides that toggle when Settings has a Token Plan base URL **or** when only the container `MIMO_PROXY_URL` is Token Plan (no Settings URL needed). Pay-as-you-go native search remains available if Settings points at `https://api.xiaomimimo.com/v1`. Function/MCP tools still go through.

Structured output uses Xiaomi JSON mode (`response_format: { "type": "json_object" }`) plus a JSON schema instruction in the prompt ([Xiaomi structured output](https://mimo.mi.com/docs/en-US/quick-start/usage-guide/text-generation/structured-output)). Group-chat supervisor selection uses the same JSON mode (not `tool_choice: required`, which Xiaomi treats as `auto`). Xiaomi JSON mode guarantees syntax only, so ChatHub also checks tool names and required arguments. A plain-text reply, empty `tool_calls`, malformed entries, or invented names fail the turn instead of ending it with no agent. Use `wait_for_user_input` when no agent should speak. ChatHub does not send OpenAI `json_schema` or a `user` field.

Multi-turn tool calls in thinking mode must keep `reasoning_content` on assistant messages. ChatHub maps stored `reasoning.content` when present and only injects an empty string when that history is missing. Fetch models excludes TTS/ASR/voice-clone/voice-design ids from the chat list.

Brand mark: ChatHub vendors the official Xiaomi MiMo logo from `@lobehub/icons-static-*` under `public/icons/providers/mimo*` (the React `@lobehub/icons` package ChatHub pins is still 2.x; XiaomiMiMo landed in v3+ as `xiaomimimo`). Settings and model pickers use that local asset for `id: mimo`.

Cache telemetry is `usage.prompt_tokens_details.cached_tokens`. Use `DEBUG_MIMO_CACHE=1` on the **ChatHub container** (see the table below). Host `~/.bashrc` does not feed Docker. ChatHub does not invent cache request fields.

If chat fails with **`400 Invalid request parameters`** on Token Plan while Settings connectivity check still passes, the check body is a short hello with no tools and no out-of-range sampling. Current builds whitelist the [official request body](https://mimo.mi.com/docs/en-US/api/chat/openai-api) only, clamp `temperature` to `[0, 1.5]` / `top_p` to `[0.01, 1.0]`, and omit native `web_search` on Token Plan hosts. Remaining 400s include temperature above 1.5 (`param=temperature must be within [0, 1.5]`), `{ type: web_search }` without the Xiaomi plugin, and JSON `null` for `frequency_penalty` / `presence_penalty` (empty `param`). The chat error should now include Xiaomi’s `error.param` text, not only `Param Incorrect`. Set `MIMO_API_KEY` / `MIMO_PROXY_URL` on the container, use a `tp-...` key with `https://token-plan-cn.xiaomimimo.com/v1` (or your cluster host from the Token Plan page), and do not mix pay-as-you-go `sk-...` keys with the Token Plan base URL ([error codes](https://mimo.mi.com/docs/en-US/api/guidance/error-codes)).

## StepFun

```env
STEPFUN_API_KEY=...
# Optional custom HTTP endpoint (international Step Plan default):
# STEPFUN_PROXY_URL=https://api.stepfun.ai/step_plan/v1
# International pay-as-you-go keys use a different path:
# STEPFUN_PROXY_URL=https://api.stepfun.ai/v1
# China platform (pay-as-you-go, or /step_plan/v1 for Step Plan):
# STEPFUN_PROXY_URL=https://api.stepfun.com/v1
# Optional troubleshooting:
# DEBUG_STEPFUN_CACHE=1
# DEBUG_STEPFUN_CHAT_COMPLETION=1
```

StepFun is a first-class OpenAI Chat Completions provider (`id: stepfun`). The default base URL is `https://api.stepfun.ai/step_plan/v1`, the international [Step Plan](https://platform.stepfun.ai/docs/en/step-plan/overview) subscription path. Auth is `Authorization: Bearer $STEPFUN_API_KEY`. Settings → Provider can override the base URL. `STEPFUN_PROXY_URL` is the server fallback.

A key works on one platform and one product. Create international keys at [platform.stepfun.ai](https://platform.stepfun.ai/interface-key) and China keys at [platform.stepfun.com](https://platform.stepfun.com/interface-key). A Step Plan key works only on the `step_plan` path: `https://api.stepfun.ai/step_plan/v1` (China: `https://api.stepfun.com/step_plan/v1`). A pay-as-you-go key needs the base URL `https://api.stepfun.ai/v1` (China: `https://api.stepfun.com/v1`).

Built-in card:

- `step-5`: flagship reasoning model. Text, image, and video input, 1,024,000-token context, 64,000 max output, function calling, JSON Schema structured output.

Pricing in the model bank uses the international USD rates: $1.00 input, $0.10 cached input, and $2.70 output per 1M tokens ([pricing](https://platform.stepfun.ai/docs/en/guides/pricing/details)). China CNY rates are on the [China price page](https://platform.stepfun.com/docs/zh/guides/pricing/details). Step Plan calls draw plan Credits instead. The [Balance & usage](#balance--usage) card on Settings → StepFun shows the Credits left this month, read with the same Step Plan key.

StepFun documents `reasoning_effort` (`low`, `medium`, `high`, `xhigh`, `max`) for `step-5` ([reasoning models](https://platform.stepfun.ai/docs/en/guides/developer/reasoning)). The gear icon next to the model picker shows a **Reasoning intensity (Step)** slider with those five values, and ChatHub sends the chosen value as `reasoning_effort`. With no saved choice it sends `xhigh`. StepFun's own default recommendation is `medium`. Other StepFun models, including fetched ones, have no gear option. See [Model Extension Options](Model-Extension-Options).

StepFun caches the prompt prefix automatically once a request exceeds 256 tokens ([prompt caching](https://platform.stepfun.ai/docs/en/guides/developer/prompt-cache)). ChatHub reads the hit count from `usage.prompt_tokens_details.cached_tokens` and sends no cache field. Two rules keep the prefix stable for this provider. ChatHub does not send earlier assistant reasoning back, because StepFun bills replayed reasoning as uncached input on every tool round. Time and random placeholders such as `{{datetime}}` stay unexpanded in system prompts, because a system prompt that changes per request never hits. Set `DEBUG_STEPFUN_CACHE=1` on the ChatHub container to log cached-token numbers (see the table below).

`step-5` has no built-in web search. StepFun's `web_search` tool is not available on it ([tool calling](https://platform.stepfun.ai/docs/en/api-reference/tool-call)). Search uses ChatHub web browsing or MCP search through function calling.

**Fetch models** reads `/v1/models` and keeps the chat models, for example `step-5-preview` and `step-3.7-flash`. It drops the `stepaudio-*` audio models and `dr-search-api`.

Troubleshooting:

- `402 quota_exceeded` on Connectivity Check with a Step Plan key: the base URL is a pay-as-you-go `/v1` path. Clear it, or set it to `https://api.stepfun.ai/step_plan/v1`.
- `401 Incorrect API key provided`: the key belongs to the other platform. An international key fails on `api.stepfun.com`.

## OpenAI-compatible (fixed GPT gateway)

Use an OpenAI-style HTTP API that can serve ChatHub's fixed compatible GPT chat catalog. The fixed chat cards are `gpt-6.3-astra`, `gpt-6.2-astra`, then `gpt-6.1-sol`. ChatHub uses an 872,000-token window for GPT-6.3 Astra and 1,050,000 tokens for the other two models. All three allow up to 128,000 output tokens, with text and image input, function calling, structured output, and Chat Completions plus Responses support. This provider is chat-only; use [OpenAI Image](#openai-image) for managed `gpt-image-2` generation.

The UI does not allow adding/fetching arbitrary model IDs for this provider; configured database models are filtered to known built-in IDs. `gpt-6.1-sol` is the connection-check model. The "Use the model's built-in search engine" toggle is available in the search panel -- when OFF (default), ChatHub uses its own web-browsing tools; when ON, search params are sent to the gateway.

Reasoning effort follows the selected model rather than one shared GPT-5 range:

- `gpt-6.3-astra`: `low`, `medium`, `high`, `xhigh`, `max` (unset / `none` / `minimal` send `xhigh`; official `none` is HTTP 400)
- `gpt-6.2-astra`: `low`, `medium`, `high`, `xhigh`, `max` (unset / `none` / `minimal` send `xhigh`; official `none` is HTTP 400)
- `gpt-6.1-sol`: `low`, `medium`, `high`, `xhigh`, `max` (unset / `none` / `minimal` send `xhigh`; official default is `medium`)
- Leftover `gpt-6-astra`: `low`, `medium`, `high`, `xhigh`, `max` (unset / `none` / `minimal` send `high`; official `none` is HTTP 400)
- Leftover `gpt-5.6-sol`: `high`, `xhigh`, `max` (quality floor `high`)
- Leftover GPT-5.5 family: `high`, `xhigh`
- Native GPT-5.6 Terra/Luna (not cloned on this provider): `none`, `low`, `medium`, `high`, `xhigh`, `max`
- Earlier leftover GPT-5 ids: `minimal`, `low`, `medium`, `high`
- Unsupported saved values after switching models fall back to `medium`, except GPT-6 Astra, GPT-5.6 Sol, and GPT-5.5 map too-low values to `high`, and GPT-6.3 Astra, GPT-6.2 Astra, and GPT-6.1 Sol map unset / `none` / `minimal` to `xhigh`

By default, requests use the Chat Completions-compatible path. Use the **OpenAI-compatible API route** radio in provider settings to choose `Chat Completions` or `Responses API`; choose Responses only if your gateway supports `/v1/responses` and OpenAI Responses typed streaming/tool semantics. That radio applies to Graphile background chat as well as the browser send path and Settings Check — not only the Check button. Official OpenAI documents that GPT-6.3 Astra, GPT-6.2 Astra, and GPT-6.1 Sol tool calling requires Responses; enable that radio for those tools on OpenAI-shaped gateways. Native OpenAI routing is separate and automatic for GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Astra, and GPT-6.1 Sol tools; this compatible radio is not auto-forced. Chat Completions sends the selected value as top-level `reasoning_effort`; Responses sends it as `reasoning: { effort }`.

Connectivity Check streams like chat (`stream: true`) on both Chat Completions and Responses so the gateway can record First/TTFT. Compatible probes still omit `max_tokens` / `max_output_tokens`. Check passes on streamed text, reasoning, or an explicit completed terminal (`stop` / `completed`) even if `output_text` is empty. A stream that just closes without that terminal still fails. Incomplete or error terminals still fail.

OpenAI-compatible cache behavior is configured separately from the API route. See [OpenAI Compatible Cache Matrix](OpenAI-Compatible-Cache-Matrix) for the preset matrix and probe workflow. Current built-in modes:

- `Prompt key + store`: Responses API on; Chat `prompt_cache_key`, no `Session_id`; Responses derived `prompt_cache_key`, no `Session_id`, `store:true`; optional Responses parameter fields omitted. This is the shared mode verified for `pptoken.org` and `apikl.ai`.
- `Custom`: exact Chat/Responses cache fields and Responses parameter fields confirmed by the provider probe.

```env
OPENAICOMPATIBLE_API_KEY=your-key
OPENAICOMPATIBLE_PROXY_URL=https://your-host/v1
```

## Anthropic-compatible (fixed Claude gateway)

Use an Anthropic Messages API-compatible HTTP endpoint. The runtime calls `/v1/messages` relative to `ANTHROPICCOMPATIBLE_PROXY_URL`. By default, requests use Anthropic-style `x-api-key` authentication. Set `ANTHROPICCOMPATIBLE_AUTH_MODE=bearer` for gateways that require `Authorization: Bearer` instead (e.g. HaloCloud). The UI also exposes an **Auth Mode** dropdown in the provider settings page. The UI uses a fixed Claude model list (`claude-sonnet-5-5` and `claude-opus-5-5`; Connectivity Check uses `claude-sonnet-5-5`), so the gateway must serve those ids. You cannot add or fetch other model IDs for this provider. The "Use the model's built-in search engine" toggle is available in the search panel -- when OFF (default), ChatHub uses its own web-browsing tools; when ON, search params are sent to the gateway.

```env
ANTHROPICCOMPATIBLE_API_KEY=your-key
ANTHROPICCOMPATIBLE_PROXY_URL=https://your-host
# Auth mode: 'api-key' (default, Anthropic native x-api-key) or 'bearer' (Authorization: Bearer)
# ANTHROPICCOMPATIBLE_AUTH_MODE=api-key
# Optional troubleshooting:
# DEBUG_ANTHROPICCOMPATIBLE_CHAT_COMPLETION=1
```

When the provider debug flags above are enabled, ChatHub prints a structured `[provider-debug:request]` line before the upstream call. Use it to confirm redacted `baseURL`, full `effectiveURL`, route, model, turn shape, tools count, and payload fingerprint when debugging endpoint errors such as `url.not_found`. These flags also enable raw request/stream debug logs, so do not leave them enabled in privacy-sensitive production sessions.

## Ollama (local models)

No API key is required for a default local daemon. Disable discovery if you do not use Ollama on the server:

```env
# ENABLED_OLLAMA=0
```

## Prompt Cache Stability

Anthropic and OpenAI-compatible providers benefit from prompt caching when the historical message prefix is byte-for-byte stable across requests. ChatHub applies the following rules to maximise cache hits:

- **Placeholder variables** (`{{time}}`, `{{date}}`, `{{datetime}}`, etc.) are only expanded in the **system** message and the **latest user** message. Historical messages that were already expanded when originally sent are left untouched, so the prefix does not change on every request.
- **Thinking / reasoning blocks** from Anthropic extended thinking (including `display: "omitted"`) are replayed unchanged: one signed `thinking` block carries the original signature and text; `redacted_thinking` blocks carry their encrypted `data` field verbatim. This preserves the cryptographic signature that Anthropic requires for multi-turn and tool-use reasoning continuity.
- **OpenAI-compatible request payloads** use an explicit field allowlist. In **Chat Completions** mode, only documented Chat Completions fields are forwarded (`messages`, `model`, `temperature`, `top_p`, `max_tokens`, `frequency_penalty`, `presence_penalty`, `n`, `stop`, `response_format`, `tools`, `tool_choice`, `reasoning_effort`), plus cache hints only when enabled by the provider cache matrix. In **Responses** mode, `reasoning_effort` is converted to `reasoning.effort`; built-in presets apply verified parameter behavior, while `Custom` can send or omit `max_tokens`, `max_output_tokens`, `truncation`, and `verbosity` according to the expanded matrix. Internal routing flags (`apiMode`, `openAICompatCache`, `openAICompatResponsesParams`, `enabledContextCaching`, `enabledSearch`, `provider`, `responseMode`, `thinkingBudget`, `urlContext`, `reasoning_split`) are always stripped so they never leak into the gateway request body.

## Provider Cache Diagnostics

Use cache-only switches for safe production troubleshooting. They are separate
from raw `DEBUG_*_CHAT_COMPLETION` and
`DEBUG_OPENAICOMPATIBLE_RESPONSES` transport logs:

| Provider path             | Cache switch                        | Behavior                                                                                                           |
| ------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| OpenAI                    | `DEBUG_OPENAI_CACHE=1`              | Platform GPT-5.6+ and ChatGPT / Codex OAuth chat use a server-derived `prompt_cache_key` when available. |
| Azure OpenAI              | `DEBUG_AZURE_CACHE=1`               | Supported usage telemetry and the same trusted-key strategy for eligible models.                                   |
| OpenAI-compatible         | `DEBUG_OPENAICOMPATIBLE_CACHE=1`    | Existing provider cache matrix remains authoritative.                                                              |
| Moonshot/Kimi             | `DEBUG_MOONSHOT_CACHE=1`            | Automatic provider cache observability only.                                                                       |
| DeepSeek                  | `DEBUG_DEEPSEEK_CACHE=1`            | Supported hit/miss cache telemetry from native token usage; no cache hints are invented.                           |
| MiniMax                   | `DEBUG_MINIMAX_CACHE=1`             | Passive cache observability only.                                                                                  |
| Anthropic                 | `DEBUG_ANTHROPIC_CACHE=1`           | Reports final `cache_control` breakpoint count and effective TTL without adding markers.                           |
| Anthropic-compatible      | `DEBUG_ANTHROPICCOMPATIBLE_CACHE=1` | Reports existing configured compatible behavior only.                                                              |
| Google Gemini / Vertex AI | `DEBUG_GOOGLE_CACHE=1`              | Automatic cache usage observability; no cached-content resources are created.                                      |
| Azure AI Inference        | `DEBUG_AZUREAI_CACHE=1`             | Explicitly `unobservable`; no counters are fabricated.                                                             |
| Zhipu (GLM)               | `DEBUG_ZHIPU_CACHE=1`               | Implicit prefix caching; reads `usage.prompt_tokens_details.cached_tokens`; no request fields are sent.            |
| Xiaomi MiMo               | `DEBUG_MIMO_CACHE=1`                | Reads `usage.prompt_tokens_details.cached_tokens`; no cache request fields are sent.                               |
| StepFun                   | `DEBUG_STEPFUN_CACHE=1`             | Automatic prefix caching; reads `usage.prompt_tokens_details.cached_tokens`; no cache request fields are sent.     |

These switches emit bounded `request`, `usage`, `usage_missing`, and
`terminal_error` JSON. They require `KEY_VAULTS_SECRET` or `NEXT_AUTH_SECRET`
for deployment-keyed HMAC-SHA-256 correlations and never log prompts, raw
model/response IDs, cache keys, URLs, headers, schemas, tool content, or
provider response bodies.

DeepSeek exposes `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`, so
its shared `cacheSupport` value is `supported`. Anthropic's request event reports
`cacheControlBreakpointCount` and `cacheTTL` (`5m`, `1h`, or `mixed`) from the
final provider payload; an ephemeral marker without an explicit TTL uses the
documented `5m` default.

`cacheStatus=miss` requires explicit provider telemetry. A reported zero remains
zero; an absent counter remains absent and produces `not_reported`, not a
synthetic miss. Use `continuationId` to join a local tool batch to the following
provider request and terminal cache event. Provider-native search is a
`delegated`/`handed_off` tool; ChatHub's built-in web search is `builtin`.
