# Debug and Diagnostics

ChatHub provides several ways to enable diagnostic logging. This page explains each switch, what it does, and the safety boundaries.

---

## CHATHUB_DEBUG=1 (Server — Safe Default)

Set this environment variable to change the server-side Pino logger from `info` to `debug`.

```bash
CHATHUB_DEBUG=1
```

### What it does

- Enables `pino.debug()` logs in key server flows:
  - tRPC request/response timing (lambda, edge, async routers)
  - Database connection timing
  - MCP tool call timing and counts
  - Chat message routing timing
- Pino redacts common top-level secret keys (`apiKey`, `token`, `password`, `authorization`, etc.)

### What it does NOT do

- Does **not** auto-enable any `debug()` package namespaces
- Does **not** log user prompts, responses, or raw stream chunks
- Does **not** log nested secrets (redaction only covers top-level keys)

### Override with explicit LOG_LEVEL

If you set `LOG_LEVEL`, it takes precedence over `CHATHUB_DEBUG`:

```bash
LOG_LEVEL=warn   # Pino stays at warn even if CHATHUB_DEBUG=1
```

---

## DEBUG=... (Server — Explicit Opt-In)

The standard Node.js `debug` package environment variable. Use this to enable specific namespaces.

```bash
DEBUG=lobe-async:*,lobe-server:discover
```

### Important safety warning

The codebase contains 70+ debug namespaces. Many use `%O` or `%o` to print full objects, which can include:

- Auth tokens and API keys
- User prompts and model responses
- File contents (base64)
- OIDC session data and JWTs
- Search request bodies

**Only enable namespaces you have individually audited.** Do not use broad wildcards like `lobe-*` or `*` in production.

### Common namespace examples

| Namespace | What it logs | Safe? |
| --------- | ------------ | ----- |
| `lobe-async:*` | Async tRPC init / middleware / errors | Generally safe |
| `lobe-server:discover` | Plugin discovery operations | Generally safe |
| `lobe-mcp:oauth-discovery` | MCP OAuth metadata discovery | Safe (URLs only) |
| `lobe-mcp:oauth-service` | MCP OAuth token exchange/refresh | Safe (status/timing only) |
| `lobe-oidc:handoff` | OIDC handoff route | Safe |
| `config-router` | Config router operations | Safe |
| `lobe-cost:*` | Cost calculation numbers | Safe |

### Namespaces to avoid in production

| Namespace | Why |
| --------- | --- |
| `lobe-mcp:client` | Logs tool arguments and results |
| `lobe-model-runtime:*` | Logs prompts, responses, tool inputs |
| `lobe-image:*` | Logs image prompts, URLs, generation params |
| `lobe-search:*` | Logs search request bodies (may contain API keys) |
| `lobe-oidc:adapter` | Logs full OIDC session / payload objects |
| `lobe-trpc:*` | Logs context params including auth headers |
| `lobe-chat:*` | Logs instructions, agent config, supervisor decisions |
| `context-engine:*` | Logs system roles, input templates, vision descriptions |
| `electron-server-ipc:*` | Logs request params including file contents |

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

These are **prompt-adjacent data**. Only enable this in development or when actively debugging chat routing issues.

---

## Provider Raw Stream Debugging (Privacy Risk)

These flags dump raw HTTP request/response stream chunks to the console. They are **never** enabled by `CHATHUB_DEBUG=1`.

```bash
DEBUG_OPENAI_CHAT_COMPLETION=1
DEBUG_ANTHROPIC_CHAT_COMPLETION=1
DEBUG_MOONSHOT_CHAT_COMPLETION=1
DEBUG_MINIMAX_CHAT_COMPLETION=1
DEBUG_DEEPSEEK_CHAT_COMPLETION=1
DEBUG_GOOGLE_CHAT_COMPLETION=1
DEBUG_AZURE_CHAT_COMPLETION=1
DEBUG_AZURE_AI_CHAT_COMPLETION=1
```

**Avoid in production.** These logs contain full prompts, responses, and token streams with no redaction.

---

## Observability Tools (Separate Opt-Ins)

| Tool | Env Var | Purpose |
| ---- | ------- | ------- |
| Langfuse | `ENABLE_LANGFUSE=1` | LLM tracing and observability |
| OpenTelemetry | `ENABLE_TELEMETRY=1` | Distributed tracing |

These are not affected by `CHATHUB_DEBUG=1`.

---

## Quick Reference

| Goal | Variable |
| ---- | -------- |
| Safe server diagnostics | `CHATHUB_DEBUG=1` |
| Specific server debug namespaces | `DEBUG=namespace1,namespace2` |
| Browser store debugging | `NEXT_PUBLIC_CHATHUB_DEBUG=1` |
| Raw provider streams | `DEBUG_*_CHAT_COMPLETION=1` |
| Override Pino level | `LOG_LEVEL=debug` / `LOG_LEVEL=warn` |
