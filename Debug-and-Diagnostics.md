# Debug and Diagnostics

ChatHub provides several ways to enable diagnostic logging. This page explains each switch, what it does, and the safety boundaries.

---

## Debug by Component

| Component | How to Enable | What You See | Safe for Production? |
|-----------|--------------|--------------|---------------------|
| **tRPC API** (lambda, edge, async) | `CHATHUB_DEBUG=1` | Request path + response timing | Yes |
| **Database** | `CHATHUB_DEBUG=1` | Connection timing | Yes |
| **MCP Service** | `CHATHUB_DEBUG=1` | Tool call timing + counts | Yes |
| **Chat Router** | `CHATHUB_DEBUG=1` | Message routing timing | Yes |
| **MCP OAuth** | `DEBUG=lobe-mcp:oauth-service` | OAuth flow status | Yes |
| **Tool + MCP calls** | `CHATHUB_TOOLS_DEBUG=1` / `=verbose` | Sanitized MCP/tool namespaces; verbose adds redacted tool args/results | Yes |
| **Model Runtime** | `DEBUG=lobe-model-runtime:*` | Prompts + responses | No |
| **Context Engine** | `DEBUG=context-engine:*` | System roles + templates | No |
| **Search** | `DEBUG=lobe-search:*` | Search request bodies | No |
| **OIDC** | `DEBUG=lobe-oidc:handoff` | Handoff route | Yes |
| **OIDC Adapter** | `DEBUG=lobe-oidc:adapter` | Session payloads | No |
| **Group Chat** (browser) | `NEXT_PUBLIC_CHATHUB_DEBUG=1` | Instructions + decisions | No |
| **Auth Adapter** | `DEBUG=lobe-next-auth:api:auth:adapter` | Adapter request data | No |
| **Electron IPC** | `DEBUG=electron-server-ipc:*` | File contents | No |
| **Provider Streams** | `DEBUG_OPENAI_CHAT_COMPLETION=1` | Raw stream chunks | No |
| **Provider Request Shape** | provider-specific `DEBUG_*_CHAT_COMPLETION=1` | Redacted request-shape summary plus raw debug logs | No |
| **OpenAI-Compatible Cache** | `DEBUG_OPENAICOMPATIBLE_CACHE=1` | Redacted cache fingerprints + cached-token usage | Yes |
| **Image Generation** | `DEBUG=lobe-image:*` | Image prompts + URLs | No |

---

## CHATHUB_DEBUG=1 (Server — Safe Default)

Set this environment variable to change the server-side Pino logger from `info` to `debug`.

```bash
CHATHUB_DEBUG=1
```

### What it does

Enables `pino.debug()` logs in key server flows. These logs contain **only operational metadata** — timing, counts, and IDs. No user content, prompts, or auth tokens.

Example logs you will see:

```
tRPC lambda request: POST /trpc/lambda
tRPC lambda response in 145ms
Server DB connection established in 23ms
MCP listTools completed in 312ms, count: 5
MCP callTool "search" completed in 890ms
sendMessageInServer completed in 1204ms (sessionId=abc, model=gpt-4o)
```

### What it does NOT do

| Does NOT log | Why not |
|-------------|---------|
| User prompts or message content | Not included in any pino.debug call |
| Model responses | Not included in any pino.debug call |
| Auth tokens or API keys | Pino redacts top-level secret keys |
| MCP tool arguments or results | Only timing is logged, not payloads |
| Raw stream chunks | Separate explicit flags required |
| `debug()` package namespaces | Not auto-enabled (see below) |

### Pino redaction (with caveats)

Pino redacts these exact top-level keys:

```
apiKey, authorization, Authorization, accessToken, refreshToken,
password, secret, token, cookie, x-api-key, api_key
```

**Important limitations:**
- Redaction only covers **top-level** keys. Nested objects like `{ user: { apiKey: '...' } }` are **not** redacted.
- String-formatted secrets like `"Authorization: Bearer abc"` inside a message are **not** redacted.
- The debug logs added by ChatHub only log strings (timing, counts, IDs), not objects, so these limitations do not apply to `CHATHUB_DEBUG=1` specifically. But they matter if you add your own pino logs or enable DEBUG namespaces.

### Override with explicit LOG_LEVEL

If you set `LOG_LEVEL`, it takes precedence over `CHATHUB_DEBUG`:

```bash
LOG_LEVEL=warn   # Pino stays at warn even if CHATHUB_DEBUG=1
```

---

## CHATHUB_TOOLS_DEBUG (Server — Tool + MCP, PII-Safe)

A single server-side switch that auto-enables a curated, PII-safe set of MCP and built-in tool `debug()` namespaces. It works standalone (no need to also set `CHATHUB_DEBUG=1`) and also lowers the Pino level to `debug` so structured timing logs emit. Set it as a container env var and recreate the service — no rebuild needed.

```bash
CHATHUB_TOOLS_DEBUG=1        # safe set
CHATHUB_TOOLS_DEBUG=verbose  # safe set + sanitized tool args/results
```

### Values

| Value | Effect |
|-------|--------|
| unset / `0` / `off` | Off — no auto-enable (default) |
| `1` / `true` / `on` / `safe` | Safe set: sanitized MCP + built-in tool namespaces |
| `verbose` / `2` | Safe set + sanitized `lobe-mcp:client` (tool args/results) |

An unrecognized value is treated as off with a one-line startup warning, so a typo does not silently disable diagnostics.

### What the safe set logs

Sanitized params, counts, IDs, and timing only — from `lobe-mcp:service`, `lobe-mcp:oauth-service`, `lobe-mcp:oauth-discovery`, `lobe-mcp:deps-check`, `lobe-mcp:router`, `context-engine:tools-engine`, `context-engine:processor:ToolCallProcessor`, and `context-engine:processor:ToolMessageReorder`. No prompts, no secrets, no full request/response bodies.

### What verbose adds

The verbose level adds `lobe-mcp:client`. Its tool arguments and results pass through `sanitizeToolDebugPayload` before logging, which redacts secret keys (`token`, `secret`, `password`, `apiKey`, `authorization`, `cookie`, …), truncates long strings, and caps arrays — so verbose stays safe for production troubleshooting.

### Relationship to DEBUG=...

Any explicit `DEBUG=...` namespaces are preserved and merged (deduped) with the curated sets. Namespaces that log raw user input or secrets — `lobe-search:*` (raw search queries), `lobe-chat:*` (client store debug), and the provider raw-stream flags — are never auto-enabled by this var; set them explicitly only for active debugging.

---

## DEBUG=... (Server — Explicit Opt-In)

The standard Node.js `debug` package environment variable. Use this to enable specific namespaces.

```bash
DEBUG=lobe-async:*,lobe-server:discover
```

### Critical safety warning

The codebase contains 70+ debug namespaces. Many use `%O` or `%o` to print full objects, which can include:

- Auth tokens and API keys
- User prompts and model responses
- File contents (base64)
- OIDC session data and JWTs
- Search request bodies

**Only enable namespaces you have individually audited.** Do not use broad wildcards like `lobe-*` or `*` in production.

### Safe namespaces (audited)

| Namespace | What it logs |
|-----------|-------------|
| `lobe-async:*` | Async tRPC init / middleware / errors |
| `lobe-server:discover` | Plugin discovery operations |
| `lobe-mcp:oauth-discovery` | MCP OAuth metadata discovery (URLs only) |
| `lobe-mcp:oauth-service` | MCP OAuth token exchange/refresh (status/timing only) |
| `lobe-oidc:handoff` | OIDC handoff route |
| `config-router` | Config router operations |
| `lobe-cost:*` | Cost calculation numbers |

### Unsafe namespaces (never enable in production)

| Namespace | What it logs | Risk |
|-----------|-------------|------|
| `lobe-model-runtime:*` | Prompts, responses, tool inputs | Full user content |
| `lobe-image:*` | Image prompts, URLs, generation params | Prompts |
| `lobe-search:*` | Search request bodies | API keys in requests |
| `lobe-oidc:adapter` | Full OIDC session / payload objects | Tokens, user data |
| `lobe-trpc:*` | Context params including auth headers | Auth tokens |
| `lobe-chat:*` | Instructions, agent config, supervisor decisions | System roles, prompts |
| `context-engine:*` | System roles, input templates, vision descriptions | Prompt fragments |
| `electron-server-ipc:*` | Request params including file contents | Base64 file data |

---

## NEXT_PUBLIC_CHATHUB_DEBUG=1 (Client — Browser)

Enables client-side `debug()` logs in the browser for store-level debugging (group chat, supervisor, etc.).

```bash
NEXT_PUBLIC_CHATHUB_DEBUG=1
```

### Warning

This enables `lobe-chat:*` in the browser, which logs:
- User instructions (prompts)
- Agent configuration (system roles, model settings)
- Supervisor tool parameters and decisions

These are **prompt-adjacent data**. Only enable this in development or when actively debugging chat routing issues. Never enable in production environments where user privacy matters.

---

## Provider Raw Stream Debugging (Privacy Risk)

These flags dump raw HTTP request/response stream chunks to the console. They are **never** enabled by `CHATHUB_DEBUG=1`.

```bash
DEBUG_OPENAI_CHAT_COMPLETION=1
DEBUG_OPENAICOMPATIBLE_CHAT_COMPLETION=1
DEBUG_OPENAICOMPATIBLE_RESPONSES=1
DEBUG_ANTHROPIC_CHAT_COMPLETION=1
DEBUG_ANTHROPICCOMPATIBLE_CHAT_COMPLETION=1
DEBUG_MOONSHOT_CHAT_COMPLETION=1
DEBUG_MINIMAX_CHAT_COMPLETION=1
DEBUG_DEEPSEEK_CHAT_COMPLETION=1
DEBUG_GOOGLE_CHAT_COMPLETION=1
DEBUG_AZURE_CHAT_COMPLETION=1
DEBUG_AZURE_AI_CHAT_COMPLETION=1
```

**Avoid in production.** These logs contain full prompts, responses, and token streams with no redaction.

### Structured Provider Request Debugging

Some provider debug flags also emit a redacted one-line request summary before the upstream call:

```bash
DEBUG_MOONSHOT_CHAT_COMPLETION=1
DEBUG_MINIMAX_CHAT_COMPLETION=1
DEBUG_DEEPSEEK_CHAT_COMPLETION=1
DEBUG_ANTHROPICCOMPATIBLE_CHAT_COMPLETION=1
```

Look for:

```text
[provider-debug:request] {"provider":"moonshot",...}
```

This summary is designed for endpoint and request-shape debugging, especially errors such as `url.not_found`.
It includes:

- `provider`, redacted `baseURL`, full `effectiveURL`, upstream `route`, `model`, and `stream`
- `payloadFingerprint`
- `turnShape.count` and role/content sequence
- `tools.count`, tool names, and tool fingerprint
- key parameter presence such as `temperature`, `top_p`, `thinking`, `reasoning_effort`, and `stream_options`

It does **not** log API keys, auth tokens, raw prompt text, tool arguments, image URLs, or full schemas.
The same debug flags still enable raw `[requestPayload]` and stream chunk logs, so avoid using them in privacy-sensitive production sessions.

### OpenAI-Compatible Cache Debugging

For OpenAI-compatible provider cache misses, prefer the redacted cache diagnostic flag first:

```bash
DEBUG_OPENAICOMPATIBLE_CACHE=1
```

This logs compact JSON summaries for both `/v1/chat/completions` and `/v1/responses`:

- full `effectiveURL`, route, model, stream flag, and `store`
- `prompt_cache_key` and `Session_id` presence plus short prefix/hash
- request fingerprint, turn/input shape, and message/input count
- tool names/count and tool fingerprint
- final cached-token usage when the provider returns usage

It does **not** log raw prompt text, API keys, full image URLs, full tool schemas, or tool argument JSON.

If the redacted fingerprints still do not explain a cache miss, use `DEBUG_OPENAICOMPATIBLE_CHAT_COMPLETION=1` or `DEBUG_OPENAICOMPATIBLE_RESPONSES=1` for exact payload/stream inspection. Those full debug modes can expose prompt, tool, and file context.

---

## Observability Tools (Separate Opt-Ins)

| Tool | Env Var | Purpose |
| ---- | ------- | ------- |
| Langfuse | `ENABLE_LANGFUSE=1` | LLM tracing and observability |
| OpenTelemetry | `ENABLE_TELEMETRY=1` | Distributed tracing |

These are not affected by `CHATHUB_DEBUG=1`.

---

## What Can I Actually Debug?

### With CHATHUB_DEBUG=1 alone (safe)

| Problem | What to look for |
|---------|-----------------|
| Chat feels slow | `sendMessageInServer completed in Xms` — if >2s, check MCP callTool timing |
| MCP tools not appearing | `MCP listTools completed in Xms, count: Y` — if count=0 or timeout, MCP server is down |
| DB operations lagging | `Server DB connection established in Xms` — if >100ms, check PostgreSQL |
| tRPC endpoints slow | `tRPC lambda response in Xms` — identifies slow endpoints |

### With DEBUG=... (requires audit)

| Problem | Namespace |
|---------|-----------|
| MCP OAuth flow failing | `lobe-mcp:oauth-discovery,lobe-mcp:oauth-service` |
| Async tRPC errors | `lobe-async:*` |
| Plugin discovery issues | `lobe-server:discover` |

### For errors and crashes

`CHATHUB_DEBUG=1` does **not** make errors more visible. Errors are already logged at `info` level or higher:

- tRPC errors: visible via `pino.info()` in onError handler
- MCP exceptions: visible via `console.error()` before TRPCError throw
- Model failures: visible via tRPC onError

For production error tracking, use Sentry or similar tools rather than debug logging.

---

## Quick Reference

| Goal | Variable | Safe? |
| ---- | -------- | ----- |
| Safe server diagnostics | `CHATHUB_DEBUG=1` | Yes |
| Tool + MCP call diagnostics | `CHATHUB_TOOLS_DEBUG=1` / `=verbose` | Yes (sanitized) |
| Specific server debug namespaces | `DEBUG=namespace1,namespace2` | Only if audited |
| Browser store debugging | `NEXT_PUBLIC_CHATHUB_DEBUG=1` | No (prompt-adjacent data) |
| Raw provider streams | `DEBUG_*_CHAT_COMPLETION=1` | No (full prompts/responses) |
| Override Pino level | `LOG_LEVEL=debug` / `LOG_LEVEL=warn` | Yes |
| All debug namespaces | `DEBUG=*` | **Never in production** |
