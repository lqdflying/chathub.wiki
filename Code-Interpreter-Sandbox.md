# Code Interpreter sandbox

An optional sibling container that executes Code Interpreter Python over HTTP
so Graphile (and leftover browser-fallback turns) can run code without a
connected tab.

The default backend is [langgenius/dify-sandbox](https://github.com/langgenius/dify-sandbox)
`0.2.15` (seccomp + chroot). `SANDBOX_PROVIDER=opensandbox` selects
[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) instead.
Dify setup is the rest of this page through Background generation.
OpenSandbox has its own image and limits in [OpenSandbox](#opensandbox).

---

## Why it is a separate container

Code Interpreter needs CPython, scientific packages, and an isolated sandbox. The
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

Do not invent fields. Pin **`langgenius/dify-sandbox:0.2.15`**. There is no
file-upload API; ChatHub wraps the user program so conversation files and
generated outputs travel inside the run request/response.

| Item | Value |
| --- | --- |
| Health | `GET /health` (no auth) → `ok` |
| Run | `POST /v1/sandbox/run` |
| Auth | Header `X-Api-Key` equal to the sandbox `API_KEY` |
| Body | `{ "language": "python3", "code": "...", "preload": "<ChatHub mkdir>", "enable_network": true }` |
| Transport OK | HTTP 200 and envelope `code === 0` ([Dify client](https://github.com/langgenius/dify/blob/main/api/core/helper/code_executor/code_executor.py)) |
| Execution failure | Wrapper sentinel `success: false` (exception or non-zero `sys.exit`). `data.error` is process stderr and is still shown; warnings do not fail the tool. ChatHub continues the model either way |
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
`WORKER_TIMEOUT`, `ENABLE_NETWORK`, `ENABLE_PRELOAD`, and `GIN_MODE` from the
environment.

### `code-interpreter.env`

```env
# Must equal ChatHub's CODE_INTERPRETER_SANDBOX_API_KEY.
API_KEY=<your-sandbox-api-key>
GIN_MODE=release
# Upstream default is 15s. ChatHub Code Interpreter is 60s.
WORKER_TIMEOUT=60
ENABLE_NETWORK=true
# Required. Dify 0.2.10+ ignores HTTP preload unless this is true
# (default false). ChatHub creates the per-run 0700 workdir in preload,
# which runs as root before seccomp. ChatHub generates that script
# (mkdir + chown only); it never puts model or user code there.
ENABLE_PRELOAD=true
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

Do **not** set Compose `user:` on `code-interpreter`. The image has no
`USER`; PID 1 (`/main`, boot `pip`) must be **root** so it can `chroot` and
`setuid`. Each Python run then drops to a pooled UID **10000–10999**.
`security_opt: no-new-privileges:true` is fine; it does not make the sidecar
start as a normal user.

Do **not** mix Compose `depends_on` list items with a mapping. This fails
parse (`did not find expected '-' indicator`):

```yaml
depends_on:
  - lobe-db
  - redis
  code-interpreter:
    condition: service_healthy
```

Use **only** mappings (or **only** a list, with no `condition:`):

```yaml
depends_on:
  lobe-db:
    condition: service_started
  redis:
    condition: service_started
  code-interpreter:
    condition: service_healthy
```

Validate before `up`:

```bash
docker compose config >/dev/null
```

`ENABLE_NETWORK=true` lets guest Python reach the network from the sandbox
container. ChatHub does not deploy Dify’s SSRF proxy; add one only if you want
that extra hop.

The first sandbox boot unpacks Node (noisy `node-v20…` paths — ignore them)
and `pip install`s `python-requirements.txt`. **`GET /health` can return 200
while pip is still running.** Wait for both of these lines before the first
Excel/office run:

```text
python dependencies installed
python dependencies sandbox initialized
```

```bash
docker compose logs -f --tail=200 code-interpreter
docker compose logs code-interpreter | grep -E 'sandbox initialized|PANIC|ERROR'
```

For a 1Panel layout (`lobe-chat`, host port `33210`, external
`1panel-network`), see
[Docker Deployment and Upgrades](Docker-Deployment-and-Upgrades#1panel-compose-env-files).

---

## ChatHub environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `SANDBOX_PROVIDER` | `dify` | `dify` (default) or `opensandbox`. Unknown values stay boot-safe (`not_configured`) |
| `CODE_INTERPRETER_SANDBOX_URL` | unset | DifySandbox base URL, for example `http://code-interpreter:8194` |
| `CODE_INTERPRETER_SANDBOX_API_KEY` | unset | Sent as `X-Api-Key`; must equal sandbox `API_KEY` |
| `CODE_INTERPRETER_TIMEOUT` | `60000` | Run budget in milliseconds. For Dify, keep in line with `WORKER_TIMEOUT` (seconds) |
| `CODE_INTERPRETER_MAX_FILE_BYTES` | `10485760` | Per-file cap for inputs and collected outputs |
| `CODE_INTERPRETER_MAX_FILE_COUNT` | `20` | Max files gathered or returned |
| `CODE_INTERPRETER_MAX_STDOUT_CHARS` | `200000` | Stdout/stderr cap before persist |
| `OPENSANDBOX_SERVER_URL` | unset | OpenSandbox lifecycle server, for example `http://opensandbox:8090` |
| `OPENSANDBOX_API_KEY` | unset | Sent as `OPEN-SANDBOX-API-KEY`. Must equal the server key |
| `OPENSANDBOX_IMAGE` | unset | Sandbox image. Required together with the server URL |
| `OPENSANDBOX_CPU` | `1` | Per-sandbox CPU cap |
| `OPENSANDBOX_MEMORY` | `2Gi` | Per-sandbox memory cap |
| `OPENSANDBOX_READY_TIMEOUT` | `60000` | Milliseconds for create plus execd ready. Code still uses `CODE_INTERPRETER_TIMEOUT` |
| `OPENSANDBOX_EGRESS_ALLOW` | unset | Comma-separated domains. Unset sends no network policy |

Rotate the API key by changing both sides and recreating the containers.
Leaving the Dify URL unset, or leaving either OpenSandbox URL or image unset,
is the supported “no sandbox” mode for that backend.

---

## Adding pip packages

Guest Python **cannot** `pip install` (seccomp). The LLM `packages` argument
is advisory only.

1. Write `python-requirements.txt` on the **host** bind that maps to
   `/dependencies` (mode **`644`**, directory **`755`**). Do not use `777`.
2. Recreate the sidecar so boot pip runs:
   `docker compose up -d --force-recreate code-interpreter`
3. Wait for `python dependencies installed` and
   `python dependencies sandbox initialized`.

`POST /v1/sandbox/dependencies/update` with `{ "language": "python3" }` does
**not** take a package list and does **not** replace that boot install. After
you change the requirements file, recreate (or restart) the container.

The `0.2.15` image already has `httpx`, `requests`, `jinja2`, and `PySocks`.
A practical office/data set (verified on a 1Panel host with Python 3.14
wheels):

```text
numpy
pandas
openpyxl
xlrd
odfpy
python-dateutil
pytz
chardet
matplotlib
pillow
reportlab
python-docx
python-pptx
lxml
beautifulsoup4
pyyaml
tabulate
```

Skip `seaborn` (the tool prompt forbids it), `opencv-python` (needs `libGL`),
`playwright`, and huge ML stacks. Do not pin ancient `numpy==1.20.3` (can
panic pip at boot). Comment lines in the file may be logged as fake package
names; that is a Dify quirk and is harmless.

Special libraries (`openai`, …) also go in this file. Tell **that assistant**
in its system prompt; do not change ChatHub’s builtin Code Interpreter
prompt. ChatHub’s `OPENAI_API_KEY` is **not** injected into guest Python.

There is no per-request `pip install`. Scientific packages that need blocked
syscalls (some C extensions, `subprocess`) fail inside seccomp. That is a
sandbox limit, not a ChatHub bug.

---

## Files

The directory and seccomp limits in this section are the Dify sandbox.
OpenSandbox file rules are in [OpenSandbox](#opensandbox). Generated files
from either backend are stored the same way.

ChatHub creates a **per-run** directory `/tmp/chathub-ci-<token>` (mode `0700`)
inside the sandbox chroot, writes conversation files there, sets
`MPLBACKEND=Agg`, `MPLCONFIGDIR` / `HOME` / XDG dirs to that folder, and
`MPL_IGNORE_SYSTEM_FONTS=1`, then runs the user program and collects outputs.
Graphile does not need the tab for that. After DifySandbox `Chroot(".")`,
guest `/tmp` is the sidecar’s `/var/sandbox/sandbox-python/tmp`. Do **not**
mount a shared `/mnt/data` volume; that would mix files across pooled UIDs
(10,000–10,999).

`MPL_IGNORE_SYSTEM_FONTS` is required for plots, not a speed tweak.
Matplotlib’s `import pyplot` otherwise runs `fc-list`
([font_manager.py](https://github.com/matplotlib/matplotlib/blob/v3.11.1/lib/matplotlib/font_manager.py)).
The sandbox cannot `execve`. If `clone3`/`pipe2`/`posix_spawn` are allowed, a
real `subprocess` hangs until the 60s timeout. ChatHub also stubs
`subprocess.Popen`, `os.fork`, `os.posix_spawn`, and
`_posixsubprocess.fork_exec` so those fail immediately with
`FileNotFoundError`, forces `MPLBACKEND=Agg`, pins OpenBLAS/OpenMP to one
thread, and points fontconfig at an empty session-dir config
([fonts-conf `FONTCONFIG_FILE`](https://www.freedesktop.org/software/fontconfig/fontconfig-user.html)).
A retry after a 60s `import pyplot` timeout is not a font-cache rebuild — it
will hang again. `import matplotlib` can succeed while `import pyplot` hangs
inside `font_manager.FontManager` (`threading.Timer.start` without `clone3`,
or `Path.unlink` on the font-cache lock after the scan). ChatHub no-ops
`threading.Timer` and `unlink` for that. Bundled matplotlib fonts still work. You do not need to set
those variables in the Python snippet. `plt.show()` saves each open figure as
`plot_N.png` and closes it (matplotlib’s Agg `show` is otherwise a no-op).
Guest `subprocess` / `os.system`
cannot start binaries. Guest `os.remove` / `unlink` are ignored (Dify would
kill the process).

The workdir is created in Dify **`preload`**, which runs as **root before**
chroot, seccomp, and setuid. Guest Python cannot `os.makedirs` / `os.chdir` /
`os.remove`: Dify 0.2.15 returns errno for `mkdir` and **kills** the process
on `chdir`/`unlink`
([syscalls_amd64.go](https://github.com/langgenius/dify-sandbox/blob/0.2.15/internal/static/python_syscall/syscalls_amd64.go)).
Dify **0.2.10+ discards** `preload` unless the sidecar sets
`ENABLE_PRELOAD=true`
([python.go](https://github.com/langgenius/dify-sandbox/blob/0.2.15/internal/service/python.go)).
ChatHub patches `open`, `io.open`, and `getcwd` so relative paths still land in that
directory. Stdlib `zipfile` (xlsx/docx/pptx/ods) calls `io.open`, which is only
an alias for builtin `open` at interpreter start — patching `open` alone leaves
those writes on the unwritable jail root (`PermissionError`). Leftover `chathub-ci-*` dirs are not deleted (unlink is blocked);
recreate the sidecar if you need to reclaim space.

Any **chat attachment** on that topic is copied (images included), not
Excel-only. Knowledge Base files are MarkItDown/RAG only unless also attached
to the message. With the package list above, typical analysis works for
`.xlsx` `.xls` `.csv` `.docx` `.pptx` `.ods` `.html` `.json` `.txt`. `reportlab`
**writes** PDFs; add `pypdf` if you need Python text extract. Legacy `.doc` /
`.ppt` are not supported.

Which conversation files are included depends on the thread:

- **Main topic** — attachments and prior Code Interpreter outputs on the main
  topic only. Portal-thread files are excluded.
- **Portal thread** — that thread plus its main-topic prefix (the same scope
  as the visible chat). Sibling portal threads are excluded.

Messages are queried **newest first** (pages of 1000, stop after enough files
or 50 pages). Duplicate basenames keep the **newest** file. Edited inputs are
returned; unchanged inputs are not echoed. `sys.exit(0)` is success;
non-zero `sys.exit` is a failed run. Tool `success` follows that wrapper
sentinel, not process stderr: `requests` or matplotlib warnings still appear
as stderr but do not fail the tool. ChatHub does not import matplotlib until
your code does (so `print("hello")` is not killed by a sidecar matplotlib
wheel). Filenames are basenames only. Oversized
files are skipped. Code, stdout, and filenames are never written to
generation-debug logs.

Generated files, including PDF and Office documents, are uploaded to object
storage with their real content type and shown on the **Code Interpreter tool
card** — preview (image/video), a copyable URL, and Download. The copyable URL
is the same kind of link Picbed uses when the bucket is public. Otherwise it is
the ChatHub file link (`/webapi/files/...`), which opens while you are signed
in. The assistant's next reply links that URL when it names the file or
uses `https://<your-chat-host>/<filename>`. A link to a different site, and
code in the reply, stay as written. Download fetches the file through
ChatHub, so it does not depend on bucket CORS. Files are **not** added to the
Picbed library. The builtin card opens on that gallery by default; on a phone
the panel/logs icons stay visible so you can still inspect raw JSON.

---

## Background generation

Enabling Code Interpreter does **not** force the whole turn onto the connected
tab. Search and other server tools still enqueue on Graphile. When the model
calls `python`, the worker posts to the configured sandbox and continues.

Image-generation chat tools (DALL·E), Kagi, and non-HTTP MCP still require the
tab for the **whole** send. See
[Background Conversation Generation](Background-Conversation-Generation).

---

## OpenSandbox

Set `SANDBOX_PROVIDER=opensandbox` when each run should get a fresh container
with a normal Linux userland (`subprocess`, `mkdir`, `chdir`, and `unlink`
work). Dify stays the default. Switching back is `SANDBOX_PROVIDER=dify`.

ChatHub talks only to the OpenSandbox lifecycle server and reaches execd
through that server's proxy. Build the sandbox image on the host that runs
the server:

```bash
docker build -t chathub-sandbox-python:1 docker/opensandbox-python
```

```env
SANDBOX_PROVIDER=opensandbox
OPENSANDBOX_SERVER_URL=http://opensandbox:8090
OPENSANDBOX_API_KEY=<your-server-api-key>
OPENSANDBOX_IMAGE=chathub-sandbox-python:1
```

`CODE_INTERPRETER_TIMEOUT` and the `CODE_INTERPRETER_MAX_*` caps still apply.
`CODE_INTERPRETER_SANDBOX_URL` and `CODE_INTERPRETER_SANDBOX_API_KEY` are
Dify-only.

Packages are the ones pinned in `docker/opensandbox-python/requirements.txt`.
They are not installed from a `/dependencies` volume and not installed per
request. Change that file and rebuild the image.

The workdir is `/tmp/chathub-ci`. Conversation files are copied there by
basename. Save new files with relative paths. A write to an absolute path
outside `/dev`, `/proc`, and `/sys` is created at that path, including any
missing parent directory. If that file is still there when the run ends,
ChatHub also returns it under its basename. When more than one write shares that basename, the last change to the file contents is returned. A failed open, a read, or a same-named file in another directory does not count. Deleting it, or a temporary file
that a library removes, leaves no artifact, and a child process can read the
real path. Files in subdirectories are not returned. A download stops once
the output manifest or a file passes its size cap. `STSong.ttf` in the workdir is a link to
`/usr/share/fonts/truetype/STSong.ttf` (the WenQuanYi collection; ReportLab
5.0.1 reads it). That link is not attached to the chat.

Do not publish the lifecycle server port. The server mounts the Docker
socket (root-equivalent on the host). Server 1.1.0 defaults `network_mode` to
`host` and publishes each sandbox's execd port on `0.0.0.0`. Use bridge
networking, a dedicated sandbox bridge with ICC off, and drop sandbox-subnet
traffic to private ranges and the host. `publish_host` exists from 1.1.1.

`OPENSANDBOX_EGRESS_ALLOW` is a deny-by-default domain list. It needs the
egress sidecar (runc or Kata, not gVisor) and `network_mode = "bridge"`.
Leave it unset to send no policy. The allowlist path is not verified in
ChatHub's test environment.

---

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `yaml: did not find expected '-' indicator` | Mixed `depends_on` list and mapping; use only mappings |
| Tool result `CODE_INTERPRETER_SANDBOX_URL is not set` | Keys missing in the ChatHub env file; recreate `lobe-chat` / `chathub` |
| HTTP 401 | `CODE_INTERPRETER_SANDBOX_API_KEY` does not match sandbox `API_KEY` |
| HTTP 503 / unreachable | Sandbox not healthy, wrong URL host (use the Compose service name), or still installing dependencies |
| Timeout at ~15s | Sandbox `WORKER_TIMEOUT` still at the upstream default |
| Timeout at ~60s | User code exceeded ChatHub `CODE_INTERPRETER_TIMEOUT` |
| Timeout at ~60s after `import matplotlib.pyplot`, empty stdout | Hang, not a font-cache warmup. Do **not** retry the same snippet. `import matplotlib` can succeed while `import pyplot` blocks in `FontManager` (a `threading.Timer` when `clone3` is not allowed, or `unlink` of the matplotlib lock file which Dify kills). Confirm ChatHub is actually `1.0.27-canary.24+` with `docker inspect --format '{{.Config.Image}}' "$(docker compose ps -q lobe-chat)"` (not `printenv NEXT_PUBLIC_APP_TAG`). |
| `PermissionError` writing `.xlsx` / `.docx` / `.pptx` / `.ods` | ChatHub image still patches builtin `open` only. Recreate **ChatHub** on an image that also patches `io.open` (zipfile). Sidecar packages can be fine. |
| `ImportError` / `No module named 'pandas'` | Empty requirements, pip not finished, or missing `sandbox initialized` |
| `Sandbox could not create an isolated working directory.` | (1) Sidecar missing `ENABLE_PRELOAD=true`. Dify 0.2.10+ strips HTTP `preload` by default, so ChatHub’s mkdir never runs. Add the env, recreate **`code-interpreter`**, wait for `python dependencies sandbox initialized`, then retry. ChatHub does not need a new image if it already sends `preload`. (2) ChatHub image still mkdir’s **after** seccomp. Recreate **ChatHub** on an image that creates the workdir in Dify `preload`. Sidecar can look healthy (`GET /health` 200, `POST /v1/sandbox/run` 200). |
| Health `Healthy` but first run fails | `/health` is not pip-complete; wait for `python dependencies sandbox initialized` |
| Sidecar will not start after `user: "1000"` | Remove `user:`; PID 1 must be root |
| Seccomp / `Operation not permitted` | C extension or `subprocess` not allowed in DifySandbox. If **`print("hello")`** itself returns only `error: operation not permitted` and empty stdout, the ChatHub image is still importing matplotlib on every run; after sidecar packages finish copying, that import hits a blocked syscall and the process is killed before user code. Recreate **ChatHub** on an image that patches matplotlib only after the user imports it. |
| Tool `success: false` with useful stdout | Exception or non-zero `sys.exit` in the wrapper sentinel. Library warnings on stderr (`requests` urllib3/chardet, matplotlib fonts) do **not** fail the tool; they still show as stderr |
| `OPENSANDBOX_SERVER_URL and OPENSANDBOX_IMAGE must both be set` | `SANDBOX_PROVIDER=opensandbox` with either value missing |
| `OpenSandbox server rejected the API key.` | `OPENSANDBOX_API_KEY` does not match the lifecycle server |
| OpenSandbox was not ready | Create plus execd `/ping` exceeded `OPENSANDBOX_READY_TIMEOUT` |
| OpenSandbox stdout with no files | `sandbox_collect_failed`: the manifest or a download failed. Stdout and stderr are still returned |
| OpenSandbox sandbox left behind | `sandbox_cleanup_failed`. The server TTL still deletes it |

With `CHATHUB_GENERATION_DEBUG=1`, a healthy CI turn shows
`enqueue_persisted` → `sandbox_run_settled(outcome=ok)` → model continue.
CI no longer emits `browser_tool_stubbed` (that event is DALL·E only).
Records include counts, `httpStatus`, `exitCode`, `outcome`, and
`provider` (`dify` or `opensandbox`). OpenSandbox also emits
`sandbox_collect_failed` and `sandbox_cleanup_failed`. Records never include
code, stdout text, or filenames.
