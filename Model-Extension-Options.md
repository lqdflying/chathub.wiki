# Model Extension Options (Gear Menu)

The gear icon appears when the current model lists `settings.extendParams` in the model bank (`packages/model-bank/src/aiModels/*.ts`). ChatHub routes the popover by **runtime provider id** so only API-backed toggles appear for that vendor.

## Provider Panels

| Provider id | UI module | Typical controls |
| ------------- | --------- | ----------------- |
| `moonshot` | `MoonshotOptions` | Kimi K2.5 deep thinking, Kimi K2.6 preserved reasoning |
| `minimax` | `MinimaxOptions` | OpenAI-compat `reasoning_split` (interleaved thinking vs body), including MiniMax-M3 |
| `anthropic` / `anthropiccompatible` | `AnthropicOptions` | Prompt cache, enable deep thinking, reasoning intensity (`output_config.effort` for adaptive-capable Claude models), thinking token / adaptive vs fixed budget |
| `openai` / `openaicompatible` | `OpenAIOptions` | `reasoning_effort` (o-style), model-specific GPT-5 reasoning effort, text verbosity |
| `deepseek` | `DeepSeekOptions` | Enable reasoning toggle |
| `mimo` | `MimoOptions` | Enable reasoning toggle (`thinking.type`) |
| `zhipu` | `ZhipuOptions` | GLM deep thinking (`thinking.type`), `reasoning_effort` (`glm-5.2+` only: Max/High/Skip), Preserved Thinking (`thinking.clear_thinking: false`, ON = preserve) |

## UX Conventions

- Popover **`minWidth` 320px** for dedicated panels; Anthropic/OpenAI panels use **vertical** slider rows, **scroll** (`maxHeight`) when deep thinking exposes several rows.
- **Anthropic reasoning intensity** is exposed only on models that declare `reasoningEffort` in `extendParams` (Claude adaptive-capable ids); maps to `chatConfig.reasoningEffort` → API `output_config.effort`.
- **OpenAI** sliders (`ReasoningEffortSlider`, `GPT5ReasoningEffortSlider`, `TextVerbositySlider`) use a full-width compact track.
- **GPT-5 reasoning effort** uses model-specific stable slider positions: `gpt-5.6-sol` exposes `none`, `low`, `medium`, `high`, `xhigh`, `max`; GPT-5.5 exposes `low` through `xhigh`; earlier GPT-5 models expose `minimal` through `high`. A saved value unsupported by the newly selected model displays and sends `medium`, except GPT-5.5 keeps compatibility by mapping saved `none`/`minimal` to `low`.
- **Compatible providers** (`openaicompatible`, `anthropiccompatible`) reuse the native provider panels only for model-bank-declared `extendParams`. They use fixed built-in model lists and hide arbitrary model add/fetch UI. Native model search is **opt-in**: model cards keep `abilities.search: false` (not auto-tagged as search models) but retain `settings.searchImpl: 'params'`, so the "Use the model's built-in search engine" toggle appears in the search panel. When the toggle is OFF (default), ChatHub uses its own web-browsing tools; when ON, search params are sent to the gateway API. OpenAI-compatible Responses API mode is opt-in and should be enabled only for gateways that implement `/v1/responses` plus typed Responses streaming/tool semantics.
- **DeepSeek** reasoning toggle gates `reasoning_effort` behind `enableReasoning` and forwards `thinking.type` to the API for proper disable behavior.
- **Xiaomi MiMo** gear exposes only **Enable Deep Thinking**. ChatHub sends `thinking.type` explicitly; off overrides the vendor default-on. Native web search is the search-panel opt-in (`type: web_search`), not a gear control. There is no `reasoningEffort` field on Chat Completions.
- **Zhipu** GLM panel gates `reasoning_effort` (Max/High/Skip, mapped to `minimal` when Skip) and Preserved Thinking (`zhipuPreservedThinking`, ON = preserve → `thinking.clear_thinking: false`) behind `enableReasoning`. `glm-4.7` ships **no** `enableReasoning` toggle because Zhipu forces thinking on it, but it **does** expose Preserved Thinking (`clear_thinking` is a documented GLM-4.5+ capability orthogonal to forced thinking — it controls cross-turn replay, not current-turn thinking); the UI shows the Preserved Thinking switch on `glm-4.7` without requiring a reasoning toggle, and the service emits `thinking: { type: "enabled", clear_thinking: false }` via a dedicated zhipu-only branch. (Unlike Moonshot K3, which forces both thinking and preserved reasoning, Zhipu leaves `clear_thinking` caller-controlled.) On `glm-5.2`, built-in web search or JSON mode forces `thinking.type: "disabled"` (empirical guard, not documented by Zhipu — pending canary verification). The 7 text model cards declare `settings.searchImpl: 'params'` so the "Use the model's built-in search engine" toggle appears in the search panel; `glm-5v-turbo` does not (Vision request schema has no `web_search` tool). The runtime strips Anthropic-style `budget_tokens` and Moonshot-style `keep` before sending, coerces `tool_choice` to `auto`, sets `do_sample: false` when `temperature` is `0`, and sets `tool_stream: true` only on `glm-4.6`/`glm-4.7`/`glm-5` text models when streaming with function tools.
- **Fetched provider models** can receive read-time-only `settings.extendParams` when the remote model table lacks settings storage. This is provider-scoped: DeepSeek V4 gets `enableReasoning` + `reasoningEffort`, MiniMax M-series gets `minimaxReasoningSplit`, Xiaomi MiMo V2.5 gets `enableReasoning`, Moonshot K2.5/K2.6 get their documented controls, Zhipu reasoning models get `enableReasoning` + `zhipuPreservedThinking` (plus `zhipuReasoningEffort` on `glm-5.2` and above; `glm-4.7` gets `zhipuPreservedThinking` only since thinking is forced), and Kimi K2.7 Code intentionally gets no toggle because its thinking/preserved reasoning behavior is forced by the provider.

## Legacy Sampling Controls

Generic sampling controls (`temperature`, `top_p`, `frequency_penalty`, `presence_penalty`) are intentionally not exposed in the chat toolbar. OpenAI and Moonshot request paths strip these legacy fields before provider calls so undocumented or unsupported defaults cannot leak into reasoning/tool-call payloads. Provider-specific controls should be added only through documented model gear panels and `settings.extendParams`.

## MiniMax Context Trimming

Heavy tool/plugin payloads can exceed MiniMax's effective input budget. Before the provider call, `trimMinimaxChatContext` (`src/services/chat/trimMinimaxContext.ts`) estimates size for `messages` + `tools`, derives a safe input budget from the model card, and drops oldest user/assistant turns until the estimate fits. This reduces `bad_request_error / "context window exceeds limit (2013)"`.
