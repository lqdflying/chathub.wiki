# Code Interpreter sandbox

An optional sibling container that executes Code Interpreter Python over HTTP
so Graphile (and leftover browser-fallback turns) can run code without a
connected tab.

ChatHub talks to [langgenius/dify-sandbox](https://github.com/langgenius/dify-sandbox)
`0.2.15`. Isolation is **seccomp + chroot**, not gVisor or KVM. There is no
file-upload API; ChatHub wraps the user program so conversation files and
generated outputs travel inside the run request/response.

---

## Why it is a separate container

Code Interpreter needs CPython, scientific packages, and a syscall jail. The
ChatHub runtime image is distroless — `FROM scratch` plus busybox and a copied
`node` binary, with no interpreter and no package manager.

Folding Python into that image would give up distroless for every deployment,
including those that never enable Code Interpreter. So it runs alongside,
matching the [MarkItDown sidecar](MarkItDown-Sidecar) pattern. Deployments that
do not set `CODE_INTERPRETER_SANDBOX_URL` still boot; a Code Interpreter call
returns a structured `not_configured` tool error and the model continues.
There is **no** in-browser Pyodide fallback.

---

## Official sandbox contract

Do not invent fields. Pin **`langgenius/dify-sandbox:0.2.15`**.

| Item | Value |
| --- | --- |
| Health | `GET /health` (no auth) → `ok` |
| Run | `POST /v1/sandbox/run` |
| Auth | Header `X-Api-Key` equal to the sandbox `API_KEY` |
| Body | `{ "language": "python3", "code": "...", "preload": "", "enable_network": true }` |
| Transport OK | HTTP 200 and envelope `code === 0` ([Dify client](https://github.com/langgenius/dify/blob/main/api/core/helper/code_executor/code_executor.py)) |
| Execution failure | `data.error` is stderr; ChatHub still continues the model |
| Default listen | port `8194` (`SANDBOX_PORT`) |
| Default worker timeout | **15 seconds** — ChatHub Code Interpreter is 60s, so Compose must set `WORKER_TIMEOUT=60` |

Packages are **not** micropip and are **not** installed per request. They live
in the sandbox `/dependencies` volume. If the model lists `packages`, ChatHub
counts them for debug only; missing imports fail as ordinary Python errors.

---

## Compose and env files

Put sidecar secrets in `code-interpreter.env` beside the Compose file, the
same way [MarkItDown](MarkItDown-Sidecar) uses `markitdown.env`. ChatHub reads
`SANDBOX_PROVIDER` and `CODE_INTERPRETER_*` from **its** env file (`lobe.env`
on 1Panel, or Compose `environment:`). Use the same API key on both sides.
Do **not** publish a host port; ChatHub reaches the sandbox on the Compose
network only.

You do not need Dify’s `config.yaml`. The image reads `API_KEY`,
`WORKER_TIMEOUT`, `ENABLE_NETWORK`, and `GIN_MODE` from the environment.

### `code-interpreter.env`

```env
# Must equal ChatHub's CODE_INTERPRETER_SANDBOX_API_KEY.
API_KEY=<your-sandbox-api-key>
GIN_MODE=release
# Upstream default is 15s. ChatHub Code Interpreter is 60s.
WORKER_TIMEOUT=60
ENABLE_NETWORK=true
```

### ChatHub env (`lobe.env` or Compose `environment:`)

```env
SANDBOX_PROVIDER=dify
CODE_INTERPRETER_SANDBOX_URL=http://code-interpreter:8194
CODE_INTERPRETER_SANDBOX_API_KEY=<your-sandbox-api-key>
```

`API_KEY` and `CODE_INTERPRETER_SANDBOX_API_KEY` must be identical. Rotate
both and recreate the containers.

### Compose (`env_file`)

```yaml
services:
  chathub:
    depends_on:
      code-interpreter:
        condition: service_healthy
    env_file:
      - lobe.env
    # Or keep SANDBOX_PROVIDER / CODE_INTERPRETER_* in environment: instead.

  code-interpreter:
    image: langgenius/dify-sandbox:0.2.15
    container_name: chathub-code-interpreter
    restart: always
    env_file:
      - code-interpreter.env
    volumes:
      - ./data/code-interpreter/dependencies:/dependencies
    healthcheck:
      test: ['CMD', 'curl', '-f', 'http://localhost:8194/health']
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 60s
    security_opt:
      - no-new-privileges:true
```

Keep `env_file: [code-interpreter.env]` when you copy the sidecar into a
shared Compose file that already uses `lobe.env`, `markitdown.env`, and
similar per-service files. Component-scoped env stays per-service.

`ENABLE_NETWORK=true` lets guest Python reach the network from the sandbox
container. ChatHub does not deploy Dify’s SSRF proxy; add one only if you want
that extra hop.

The first sandbox boot installs operator dependencies and can take longer than
the HTTP health check. If the first Code Interpreter call fails, wait until
`/dependencies` is ready and retry.

For a 1Panel layout (`lobe-chat`, host port `33210`, external
`1panel-network`), see
[Docker Deployment and Upgrades](Docker-Deployment-and-Upgrades#1panel-compose-env-files).

---

## ChatHub environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `SANDBOX_PROVIDER` | `dify` | Sandbox backend. Only `dify` is implemented; unknown values stay boot-safe (`not_configured`) |
| `CODE_INTERPRETER_SANDBOX_URL` | unset | DifySandbox base URL, for example `http://code-interpreter:8194` |
| `CODE_INTERPRETER_SANDBOX_API_KEY` | unset | Sent as `X-Api-Key`; must equal sandbox `API_KEY` |
| `CODE_INTERPRETER_TIMEOUT` | `60000` | HTTP abort in milliseconds. Keep in line with `WORKER_TIMEOUT` (seconds) |
| `CODE_INTERPRETER_MAX_FILE_BYTES` | `10485760` | Per-file cap for inputs and collected outputs |
| `CODE_INTERPRETER_MAX_FILE_COUNT` | `20` | Max files gathered or returned |
| `CODE_INTERPRETER_MAX_STDOUT_CHARS` | `200000` | Stdout/stderr cap before persist |

Rotate the API key by changing both sides and recreating the containers.
Leaving the URL unset is the supported “no sandbox” mode.

---

## Adding pip packages

1. Put a `python-requirements.txt` in the `/dependencies` volume (the Compose
   mount above).
2. Recreate the sandbox, or call `POST /v1/sandbox/dependencies/update` with
   `{ "language": "python3" }` and the same `X-Api-Key`.
3. List installed packages with `GET /v1/sandbox/dependencies?language=python3`.

There is no per-request `pip install`. Scientific packages that need blocked
syscalls (some C extensions, `subprocess`) fail inside seccomp. That is a
sandbox limit, not a ChatHub bug.

---

## Files

ChatHub creates a **per-run** directory `/tmp/chathub-ci-<token>` (mode `0700`)
inside the sandbox chroot, writes conversation files there, sets
`MPLBACKEND=Agg`, runs the user program, then collects outputs and removes the
directory. Graphile does not need the tab for that. After DifySandbox
`Chroot(".")`, guest `/tmp` is the sidecar’s
`/var/sandbox/sandbox-python/tmp`. Do **not** mount a shared `/mnt/data`
volume; that would mix files across pooled UIDs (10,000–10,999).

Which conversation files are included depends on the thread:

- **Main topic** — attachments and prior Code Interpreter outputs on the main
  topic only. Portal-thread files are excluded.
- **Portal thread** — that thread plus its main-topic prefix (the same scope
  as the visible chat). Sibling portal threads are excluded.

Messages are queried **newest first** (pages of 1000, stop after enough files
or 50 pages). Duplicate basenames keep the **newest** file. Edited inputs are
returned; unchanged inputs are not echoed. `sys.exit(0)` is success;
non-zero `sys.exit` is a failed run. Filenames are basenames only. Oversized
files are skipped. Code, stdout, and filenames are never written to
generation-debug logs.

---

## Background generation

Enabling Code Interpreter does **not** force the whole turn onto the connected
tab. Search and other server tools still enqueue on Graphile. When the model
calls `python`, the worker posts to this sidecar and continues.

Image-generation chat tools (DALL·E), Kagi, and non-HTTP MCP still require the
tab for the **whole** send. See
[Background Conversation Generation](Background-Conversation-Generation).

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Tool result `CODE_INTERPRETER_SANDBOX_URL is not set` | Env missing on the ChatHub container |
| HTTP 401 | `CODE_INTERPRETER_SANDBOX_API_KEY` does not match sandbox `API_KEY` |
| HTTP 503 / unreachable | Sandbox not healthy, wrong URL, or still installing dependencies |
| Timeout at ~15s | Sandbox `WORKER_TIMEOUT` still at the upstream default |
| Timeout at ~60s | User code exceeded ChatHub `CODE_INTERPRETER_TIMEOUT` |
| `ImportError` | Package not in `/dependencies`; it is not installed per request |
| Seccomp / syscall errors | C extension or `subprocess` not allowed in DifySandbox |

With `CHATHUB_GENERATION_DEBUG=1`, a healthy CI turn shows
`enqueue_persisted` → `sandbox_run_settled(outcome=ok)` → model continue.
CI no longer emits `browser_tool_stubbed` (that event is DALL·E only).
Records include counts, `httpStatus`, `exitCode`, `outcome`, and
`provider` (`dify`). They never include code, stdout text, or filenames.
