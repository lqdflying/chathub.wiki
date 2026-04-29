# Model Providers

LobeHub's documentation focuses on providers that match the extended model bank (GPT / Claude / Gemini / Kimi / MiniMax / DeepSeek), plus the two common self-hosted patterns: OpenAI-compatible gateways and Ollama.

For the complete list of supported providers, flags, and optional URLs, see [`src/envs/llm.ts`](https://github.com/lqdflying/lobehub/blob/main/src/envs/llm.ts).

## Conventions

- Setting a provider's `*_API_KEY` enables that integration.
- `ENABLED_OPENAI=0` disables the built-in OpenAI path even if `OPENAI_API_KEY` is present.
- `ENABLED_OLLAMA=0` hides Ollama from server-side discovery.

## OpenAI (GPT series)

```env
OPENAI_API_KEY=sk-...
```

## Anthropic (Claude)

```env
ANTHROPIC_API_KEY=sk-ant-...
```

## Google (Gemini)

```env
GOOGLE_API_KEY=...
```

## Moonshot (Kimi K2.x and related)

```env
MOONSHOT_API_KEY=...
```

## MiniMax

```env
MINIMAX_API_KEY=...
# Optional custom HTTP endpoint:
# MINIMAX_PROXY_URL=https://...
```

## DeepSeek

```env
DEEPSEEK_API_KEY=...
```

## OpenAI-compatible (vLLM, LiteLLM, custom gateways)

Use any OpenAI-style HTTP API. Model list can also be configured in the web UI.

```env
OPENAICOMPATIBLE_API_KEY=your-key
OPENAICOMPATIBLE_PROXY_URL=https://your-host/v1
# OPENAICOMPATIBLE_MODEL_LIST=+llama3=My Llama,+qwen2.5=Qwen 2.5
```

## Ollama (local models)

No API key is required for a default local daemon. Disable discovery if you do not use Ollama on the server:

```env
# ENABLED_OLLAMA=0
```
