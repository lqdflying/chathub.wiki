# Model Extension Options (Gear Menu)

The gear icon appears when the current model lists `settings.extendParams` in the model bank (`packages/model-bank/src/aiModels/*.ts`). LobeHub routes the popover by **runtime provider id** so only API-backed toggles appear for that vendor.

## Provider Panels

| Provider id | UI module | Typical controls |
| ------------- | --------- | ----------------- |
| `moonshot` | `MoonshotOptions` | Kimi deep thinking, kimi-k2.6 preserved reasoning |
| `minimax` | `MinimaxOptions` | OpenAI-compat `reasoning_split` (interleaved thinking vs body) |
| `anthropic` | `AnthropicOptions` | Prompt cache, enable deep thinking, reasoning intensity (`output_config.effort` for adaptive-capable Claude models), thinking token / adaptive vs fixed budget |
| `openai` | `OpenAIOptions` | `reasoning_effort` (o-style), GPT-5 reasoning effort (minimal→high), text verbosity |
| `deepseek` | `DeepSeekOptions` | Enable reasoning toggle |

## UX Conventions

- Popover **`minWidth` 320px** for dedicated panels; Anthropic/OpenAI panels use **vertical** slider rows, **scroll** (`maxHeight`) when deep thinking exposes several rows.
- **Anthropic reasoning intensity** is exposed only on models that declare `reasoningEffort` in `extendParams` (Claude adaptive-capable ids); maps to `chatConfig.reasoningEffort` → API `output_config.effort`.
- **OpenAI** sliders (`ReasoningEffortSlider`, `GPT5ReasoningEffortSlider`, `TextVerbositySlider`) use a full-width compact track.
- **DeepSeek** reasoning toggle gates `reasoning_effort` behind `enableReasoning` and forwards `thinking.type` to the API for proper disable behavior.

## MiniMax Context Trimming

Heavy tool/plugin payloads can exceed MiniMax's effective input budget. Before the provider call, `trimMinimaxChatContext` (`src/services/chat/trimMinimaxContext.ts`) estimates size for `messages` + `tools`, derives a safe input budget from the model card, and drops oldest user/assistant turns until the estimate fits. This reduces `bad_request_error / "context window exceeds limit (2013)"`.
