# Model Providers

ChatHub's documentation focuses on providers that match the extended model bank (GPT / Claude / Gemini / Kimi / MiniMax / DeepSeek), plus the two common self-hosted patterns: OpenAI-compatible gateways and Ollama.

For the complete list of supported providers, flags, and optional URLs, see [`src/envs/llm.ts`](https://github.com/lqdflying/chathub/blob/main/src/envs/llm.ts).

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

## OpenAI-compatible (fixed GPT gateway)

Use an OpenAI-style HTTP API that can serve ChatHub's fixed compatible GPT model list. The UI does not allow adding/fetching arbitrary model IDs for this provider; configured database models are filtered to known built-in IDs. The "Use the model's built-in search engine" toggle is available in the search panel -- when OFF (default), ChatHub uses its own web-browsing tools; when ON, search params are sent to the gateway.

By default, requests use the Chat Completions-compatible path. Enable the **Responses API** switch in provider settings only if your gateway supports `/v1/responses` and OpenAI Responses typed streaming/tool semantics.

```env
OPENAICOMPATIBLE_API_KEY=your-key
OPENAICOMPATIBLE_PROXY_URL=https://your-host/v1
```

## Anthropic-compatible (fixed Claude gateway)

Use an Anthropic Messages API-compatible HTTP endpoint. The runtime calls `/v1/messages` relative to `ANTHROPICCOMPATIBLE_PROXY_URL`. By default, requests use Anthropic-style `x-api-key` authentication. Set `ANTHROPICCOMPATIBLE_AUTH_MODE=bearer` for gateways that require `Authorization: Bearer` instead (e.g. HaloCloud). The UI also exposes an **Auth Mode** dropdown in the provider settings page. The UI uses a fixed Claude model list and does not allow adding/fetching arbitrary model IDs for this provider. The "Use the model's built-in search engine" toggle is available in the search panel -- when OFF (default), ChatHub uses its own web-browsing tools; when ON, search params are sent to the gateway.

```env
ANTHROPICCOMPATIBLE_API_KEY=your-key
ANTHROPICCOMPATIBLE_PROXY_URL=https://your-host
# Auth mode: 'api-key' (default, Anthropic native x-api-key) or 'bearer' (Authorization: Bearer)
# ANTHROPICCOMPATIBLE_AUTH_MODE=api-key
```

### Custom headers

Some gateways require specific HTTP headers (e.g. Claude Code client identity). Set `ANTHROPICCOMPATIBLE_DEFAULT_HEADERS` with newline-separated `key: value` pairs. These headers are included in every request to the gateway.

```env
ANTHROPICCOMPATIBLE_DEFAULT_HEADERS="User-Agent: claude-code/2.1.92
x-app: cli
X-Claude-Code-Session-Id: 550e8400-e29b-41d4-a716-446655440000"
```

## Ollama (local models)

No API key is required for a default local daemon. Disable discovery if you do not use Ollama on the server:

```env
# ENABLED_OLLAMA=0
```
