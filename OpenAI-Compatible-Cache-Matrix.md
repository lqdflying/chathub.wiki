# OpenAI Compatible Cache Matrix

ChatHub's built-in `openaicompatible` provider supports both `/v1/chat/completions` and `/v1/responses`, but compatible gateways do not all use the same cache hints. The provider settings keep **Use Responses API Specification** as the route selector and expose cache controls as a separate matrix.

## Settings Matrix

| Setting | API path | Upstream effect |
| --- | --- | --- |
| Chat `prompt_cache_key` | `/v1/chat/completions` | Derives a stable `prompt_cache_key` for cache-capable GPT/Codex-like model ids and sends it in the request body. |
| Chat `Session_id` | `/v1/chat/completions` | Sends the same derived key as the `Session_id` request header. |
| Responses `prompt_cache_key` | `/v1/responses` | Derives and sends `prompt_cache_key` when set to `Auto-generate`. |
| Responses `Session_id` | `/v1/responses` | Sends a derived `Session_id` header. This can be used without sending a body `prompt_cache_key`. |
| Responses `store` | `/v1/responses` | Sends `store:true`, `store:false`, or leaves the runtime/provider default when set to Default. |

Selecting a preset writes the full matrix. Any manual matrix edit switches the preset to `Custom`.

## Presets

| Preset | Route preference | Chat Completions cache | Responses cache | Use when |
| --- | --- | --- | --- | --- |
| `pptoken.org` | Responses API | Off/unverified | Derived `prompt_cache_key`, no `Session_id`, `store:true` | Matches legacy ChatHub Responses state-cache behavior. |
| `apikl.ai` | Responses API | Derived `prompt_cache_key` plus `Session_id` | Derived `prompt_cache_key`, no `Session_id`, `store:false` | Matches the latest user-confirmed probe result for both endpoint families. |
| `Custom` | User choice | User choice | User choice | Provider probe confirms a different combination. |

## Probe Workflow

Use the repo-local `chathub-provider-probe` skill and dedicated probe environment variables:

```bash
export PROBE_OPENAICOMPATIBLE_API_KEY='...'
export PROBE_OPENAICOMPATIBLE_PROXY_URL='https://provider.example.com/v1'
export PROBE_OPENAICOMPATIBLE_MODEL='gpt-5.5'
```

Interactive cache detection must be round-bounded:

```bash
node skills/chathub-provider-probe/scripts/probe-openai-compatible.mjs --phase cache-round --runs 6
```

Rules:

- Use six runs for the first cache round and later interactive rounds.
- Test one strategy per unconfirmed endpoint per round.
- Pause after every round and ask the user to verify the request IDs in provider dashboard/logs.
- Keep `/v1/chat/completions` and `/v1/responses` status separate.
- If one endpoint is confirmed, lock that strategy and continue only the unconfirmed endpoint.
- Use `cache-matrix` only for non-interactive exhaustion after explicit approval.

## Runtime Notes

- Provider config is stored as `openAICompatCache`.
- Legacy `responseStateMode: "provider"` normalizes to the `pptoken.org` Responses behavior when no matrix exists.
- Runtime-only fields are stripped before upstream request bodies are sent.
- Responses `Session_id`-only mode must not force a body `prompt_cache_key`.
- Cache keys are derived from stable prompt parts such as model, system/developer messages, first user message, reasoning effort, and tools.
