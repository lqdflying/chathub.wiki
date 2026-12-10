# Sandbox (OpenSandbox)

The **Sandbox** builtin (identifier `lobe-sandbox`, formerly Code Interpreter) gives the model a Linux container for the conversation. OpenSandbox is the only backend. The DifySandbox backend, `SANDBOX_PROVIDER`, and `CODE_INTERPRETER_SANDBOX_URL` / `_API_KEY` are gone.

The model can run shell commands (including background servers and long jobs), git, Node.js, and Python, and it can read, write, edit, list, and export files. The working directory is `/tmp/workspace`. Files, installs, and background processes carry over between calls in that conversation. Python variables do not. Graphile runs these calls after you close the tab. Enabling Sandbox does not force the turn onto the browser.

Server-run Sandbox calls show one success or failure line in chat. stdout, stderr, and file results stay on the server for the model. Ask the model for a summary or an export link when you need the output.

Leave the server unset if you do not need it. ChatHub still boots. A Sandbox call then returns a configuration error and the model continues.

Setup below is a single-host Docker deployment with `runc`. Kata is optional and untested. Full procedure for the image, the server, and ChatHub's env follows. Maintainer notes live in the repository under `openwiki/architecture/sandbox.md`.

## What the model can call

| API | Use |
| --- | --- |
| `runCommand` | A bash command. `background: true` starts a server or watcher and returns a command id. That process ends when the sandbox is removed. |
| `getCommandOutput` / `stopCommand` | Read or stop a background command. |
| `startJob` | A long command that keeps running after the reply, up to the runtime limit. Pass `outputDir` and write the results there. Returns a `jobId`. |
| `getJobResult` | Status, output, and links to the files kept from `outputDir`. Works after the sandbox is gone. |
| `listJobs` | Jobs started in this conversation with this sandbox, newest first. |
| `cancelJob` | Stop a running job. Output and files produced so far are kept. |
| `runPython` | Python in a new process. The old API name is `python`. Files it creates or changes stay in the sandbox for the model; ask it to export or link them. Top-level files are checked first, then files in subdirectories when they all fit in `SANDBOX_MAX_FILE_COUNT`. Otherwise the model is told which subdirectory files to export. Hidden folders, `__pycache__`, `node_modules`, `site-packages`, and `venv` are not checked. |
| `readFile` / `writeFile` / `editFile` / `listFiles` | Files in the sandbox. Relative paths start at `/tmp/workspace`. An absolute path is inside the container, not on the ChatHub host. |
| `exportFile` | Copy sandbox files into ChatHub storage and return links the model can share. One call exports up to `SANDBOX_MAX_FILE_COUNT` files. |

`packages` on `runPython` does not install anything. Use `runCommand` with `pip` or `npm`, or add the package to the image. An install lasts only while that sandbox lives.

## Background jobs

`startJob` is for work longer than one call, such as a build, training, or data processing. The conversation worker checks the job and renews its sandbox. The usual gap is 60 seconds. When the sandbox idle timeout is shorter, the next check is half that timeout, so the sandbox is renewed before it expires. The result is stored when the job ends. Nothing is posted into the chat. Ask in the same conversation and the model calls `getJobResult`.

[Sandbox Hub](Sandbox-Hub) lists recent jobs and can cancel a running one.

`OPENSANDBOX_SESSION_IDLE_TIMEOUT=0` disables jobs, because each call gets a fresh sandbox. A profile with `jobMaxRuntimeMs: 0` turns `startJob` off for that profile only. The default runtime is `SANDBOX_JOB_MAX_RUNTIME` (2 hours). One user may have `SANDBOX_JOB_MAX_RUNNING` jobs running at once (default 3).

The conversation worker must be running. With `DISABLE_CONVERSATION_WORKER=1`, a job is started and not watched, so the sandbox expires after the idle timeout. The next `getJobResult` marks it lost.

`OPENSANDBOX_SESSION_MAX_LIFETIME` shorter than the job removes the sandbox at that age. The job ends as lost, and files in `outputDir` are not kept. When the job does finish, those files are copied into the chat, up to `SANDBOX_MAX_FILE_COUNT` and `SANDBOX_MAX_FILE_BYTES`. Files over the limit are named on the job.

## Saving a file on iPhone or iPad

In the installed app, tap the file link in the reply, or Download on the file card. A reply link that points at public storage uses the same save. iOS opens the share sheet. Choose **Save to Files**. The chat stays open.

If the file takes a moment to prepare, the app asks you to confirm, then opens the share sheet. Desktop browsers and desktop installed apps download the file directly.

## Before you start

- A ChatHub image that includes this Sandbox tool.
- Root on the Docker host.
- A free subnet for sandboxes. This guide uses `172.30.0.0/24`.
- A free host port range. This guide uses `40000-41000`.
- The Docker network ChatHub already uses. This guide uses `1panel-network` as the example. The OpenSandbox server must join that network. Do not publish the server port.

## 1. Sandbox network and firewall

Sandboxes use their own bridge, with inter-container traffic off.

```bash
docker network inspect $(docker network ls -q) \
  --format '{{.Name}} {{range .IPAM.Config}}{{.Subnet}}{{end}}' | grep '172\.30\.' || true

docker network create --driver bridge --subnet 172.30.0.0/24 \
  --opt com.docker.network.bridge.enable_icc=false chathub-sbx
```

If the first command prints a line, pick another subnet and use it everywhere this guide says `172.30.0.0/24` and `172.30.0.1`.

These iptables rules keep sandbox code off the host, private ranges, cloud metadata (`169.254.0.0/16`), and other sandboxes. They are lost on reboot, so install them as a service. Docker's `DOCKER-USER` chain must exist (`iptables -S DOCKER-USER` prints `-N DOCKER-USER`).

```bash
cat > /usr/local/sbin/chathub-sbx-firewall.sh <<'EOF'
#!/bin/sh
set -eu
SBX=172.30.0.0/24
CHAIN=CHATHUB-SBX

iptables -N "$CHAIN" 2>/dev/null || iptables -F "$CHAIN"
iptables -A "$CHAIN" -m conntrack --ctstate ESTABLISHED,RELATED -j RETURN
iptables -A "$CHAIN" -d 10.0.0.0/8 -j DROP
iptables -A "$CHAIN" -d 172.16.0.0/12 -j DROP
iptables -A "$CHAIN" -d 192.168.0.0/16 -j DROP
iptables -A "$CHAIN" -d 169.254.0.0/16 -j DROP

iptables -C DOCKER-USER -s "$SBX" -j "$CHAIN" 2>/dev/null \
  || iptables -I DOCKER-USER 1 -s "$SBX" -j "$CHAIN"
iptables -C INPUT -s "$SBX" -m conntrack --ctstate NEW -j DROP 2>/dev/null \
  || iptables -I INPUT 1 -s "$SBX" -m conntrack --ctstate NEW -j DROP
EOF
chmod 0755 /usr/local/sbin/chathub-sbx-firewall.sh

cat > /etc/systemd/system/chathub-sbx-firewall.service <<'EOF'
[Unit]
Description=Firewall rules for the ChatHub OpenSandbox network
After=docker.service
PartOf=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/sbin/chathub-sbx-firewall.sh

[Install]
WantedBy=docker.service
EOF

systemctl daemon-reload
systemctl enable --now chathub-sbx-firewall.service
```

## 2. Build the sandbox image

Build `docker/opensandbox` from this repository on the host that runs OpenSandbox. The tag below is what ChatHub sends as `OPENSANDBOX_IMAGE`.

```bash
docker build -t chathub-sandbox:2 docker/opensandbox
docker run --rm chathub-sandbox:2 sh -c "python3 -c 'import pandas, matplotlib, reportlab, scipy, polars; print(\"image ok\")' && soffice --version && chromium --version"
```

The image is `python:3.12-slim` plus Node.js (npm, pnpm, yarn), git, and common CLIs (curl, jq, ripgrep, sqlite3, zip). It includes numpy, pandas, matplotlib, scipy, scikit-learn, duckdb, polars, and the office libraries, plus a `STSong.ttf` path for Chinese PDFs. It also has ffmpeg and ffprobe, pandoc, LibreOffice Writer, Calc, and Impress for headless conversion to PDF, pdflatex and xelatex with Chinese support, and headless Chromium, which loads a page and returns its HTML. Playwright is not installed. The built-in instruction does not name these programs. Put image-specific guidance in that sandbox's extra instruction in [Sandbox Hub](Sandbox-Hub). These tools make the image a few GB; the build takes several minutes. The official `opensandbox/code-interpreter` image is not this image.

**Upgrading from `chathub-sandbox:1`:** build the new tag, set `OPENSANDBOX_IMAGE=chathub-sandbox:2`, and recreate ChatHub. Use a new tag instead of rebuilding `:1`. ChatHub replaces parked sandboxes only when `OPENSANDBOX_IMAGE` changes, so a rebuilt `:1` can keep serving old sandboxes without the new tools until they idle out.

To add a package, edit `docker/opensandbox/requirements.txt` (or the apt list in the Dockerfile) and rebuild. A `pip install` inside a call is not a substitute: it disappears when that sandbox is removed.

OpenSandbox pulls an image the host does not already have when it creates a sandbox. An image already on the host is not pulled again, so prefer a versioned tag. For a private registry, add `registries` on that server in `SANDBOX_PROFILES_FILE`. Admins can pull ahead of the first user with **Prepare image** in [Sandbox Hub](Sandbox-Hub).

## 3. Start the OpenSandbox server

Tested server images: `opensandbox/server:release-1.1.0` and `release-1.1.1-rc.1`. execd image: `opensandbox/execd:v1.1.0`. `publish_host` needs 1.1.1 or later so sandbox ports are not published on public interfaces.

```bash
docker pull opensandbox/execd:v1.1.0
mkdir -p ~/chathub/opensandbox
```

`~/chathub/opensandbox/config.toml`:

```toml
[server]
host = "0.0.0.0"
port = 8090
max_sandbox_timeout_seconds = 3600

[proxy]
resolve_internal = false

[runtime]
type = "docker"
execd_image = "opensandbox/execd:v1.1.0"

[docker]
network_mode = "chathub-sbx"
host_ip = "172.30.0.1"
publish_host = "172.30.0.1"
port_range_min = 40000
port_range_max = 41000
no_new_privileges = true
pids_limit = 4096

[ingress]
mode = "direct"
```

Server 1.1.0 defaults `network_mode` to `host`. Set it. Do not add a `[secure_runtime]` block if you want `runc`.

`OPENSANDBOX_EGRESS_ALLOW` (a deny-by-default domain list) needs `[docker] network_mode = "bridge"` and the egress sidecar. It is rejected on a user-defined network such as `chathub-sbx`. Leave the allowlist unset with the network in this guide, and rely on the firewall from step 1.

`~/chathub/opensandbox.env` (mode `600`):

```bash
cd ~/chathub
[ -f opensandbox.env ] || { printf 'SANDBOX_CONFIG_PATH=/etc/opensandbox/config.toml\nOPENSANDBOX_SERVER_API_KEY=%s\n' "$(openssl rand -hex 32)" > opensandbox.env; chmod 600 opensandbox.env; }
```

Compose service. The data volume keeps renewed expiry across server recreates. Do not publish a port.

```yaml
  opensandbox:
    image: opensandbox/server:release-1.1.1-rc.1
    container_name: chathub-opensandbox
    restart: always
    env_file:
      - opensandbox.env
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./opensandbox/config.toml:/etc/opensandbox/config.toml:ro
      - ./opensandbox/data:/root/.opensandbox
    networks:
      - 1panel-network
    security_opt:
      - no-new-privileges:true
```

```bash
docker compose up -d opensandbox
docker logs chathub-opensandbox 2>&1 | tail -3
```

Expect Uvicorn on `http://0.0.0.0:8090`.

`max_sandbox_timeout_seconds` applies only when a sandbox is created, not when ChatHub renews it. The default create lifetime is about 240 seconds (60s ready + 60s call + 120s). A call budget above 3420000 ms with the default ready budget makes that create longer than 3600 seconds and every create returns HTTP 400. Raise the server setting, or lower `SANDBOX_TIMEOUT` / `SANDBOX_MAX_TIMEOUT`.

## 4. Point ChatHub at the server

Put these in ChatHub's env file (`lobe.env` on 1Panel) or its `environment:` block. `OPENSANDBOX_API_KEY` must equal `OPENSANDBOX_SERVER_API_KEY`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `OPENSANDBOX_SERVER_URL` | yes | `http://chathub-opensandbox:8090` on the shared Docker network |
| `OPENSANDBOX_API_KEY` | yes | Same value as the server's `OPENSANDBOX_SERVER_API_KEY` |
| `OPENSANDBOX_IMAGE` | yes | `chathub-sandbox:2` |
| `OPENSANDBOX_CPU` / `OPENSANDBOX_MEMORY` | no | Defaults `1` and `2Gi` |
| `OPENSANDBOX_READY_TIMEOUT` | no | Create plus execd ready, milliseconds (default `60000`) |
| `OPENSANDBOX_SESSION_IDLE_TIMEOUT` | no | Keep the conversation's sandbox this long after the last call, milliseconds (default `1800000`). `0` starts a fresh sandbox every call and disables background commands |
| `OPENSANDBOX_SESSION_MAX_LIFETIME` | no | Optional age cap in milliseconds (default `0`, no cap) |
| `SANDBOX_TIMEOUT` | no | Default per-call limit, milliseconds (default `60000`) |
| `SANDBOX_MAX_TIMEOUT` | no | Longest limit the model may request (default `600000`) |
| `SANDBOX_MAX_FILE_BYTES` | no | Per-file cap (default 10 MiB) |
| `SANDBOX_MAX_FILE_COUNT` | no | Files per `runPython` or `exportFile` call, files kept from a job's `outputDir`, and conversation files copied in (default `20`) |
| `SANDBOX_MAX_OUTPUT_CHARS` | no | stdout and stderr kept per call (default `30000`) |
| `SANDBOX_HUB_ADMINS` | no | Comma-separated user ids or emails who may add, edit, reorder, and delete profiles, prepare images, edit instructions, and set shared environment variables and files in [Sandbox Hub](Sandbox-Hub). Unset means instructions stay read-only, profile settings stay hidden, and shared variables and files cannot be changed |
| `KEY_VAULTS_SECRET` | for environment variables and files | Encrypts Sandbox Hub environment variables and files. Generate one with `openssl rand -base64 32` if ChatHub does not already have it. Without it, those details say the feature is off and saves are refused |
| `SANDBOX_JOB_MAX_RUNTIME` | no | Longest a background job may run, milliseconds (default `7200000`, 2 hours). A profile's `jobMaxRuntimeMs` overrides it. `0` turns `startJob` off |
| `SANDBOX_JOB_MAX_RUNNING` | no | Running background jobs one user may have at once (default `3`) |

If a `SANDBOX_*` limit is unset, ChatHub still reads the old name: `CODE_INTERPRETER_TIMEOUT`, `CODE_INTERPRETER_MAX_FILE_BYTES`, `CODE_INTERPRETER_MAX_FILE_COUNT`, or `CODE_INTERPRETER_MAX_STDOUT_CHARS`.

Recreate the ChatHub container after editing the env file. Turn the profile on in [Sandbox Hub](Sandbox-Hub), then enable **Sandbox** in the assistant tool picker.

Ordinary chat messages do not restart the idle timer. Only Sandbox calls do. Stop during a call cancels the turn. It does not leave a failed tool result for the model to continue from.

## Several sandboxes

`SANDBOX_PROFILES_FILE` is a YAML or JSON file mounted into the ChatHub container. It lists sandbox servers. Profiles in the file are copied into Sandbox Hub once, while the Hub has none. After that, admins manage profiles in [Sandbox Hub](Sandbox-Hub), and profile entries in the file are ignored. A server URL, API key variable, or registry login in the file still applies after you recreate ChatHub.

Each profile is its own tool, image, limits, network policy, and container. The `general` profile keeps the `lobe-sandbox` tool and the existing conversation sandbox. Its instruction is composed the same way as every other profile. Other profiles use `lobe-sandbox--<id>`.

Users turn profiles on or off in [Sandbox Hub](Sandbox-Hub). Turning one off removes that tool and its instruction from every assistant. The assistant tool picker still chooses which enabled profiles that assistant may call.

Accounts in `SANDBOX_HUB_ADMINS` can add, edit, reorder, and delete profiles, run **Prepare image**, and set shared environment variables and files. A blank image, CPU, memory, network, or time limit inherits the matching `OPENSANDBOX_*` value. `general` cannot be deleted, and neither can the last profile. Recreate ChatHub after you set `SANDBOX_HUB_ADMINS`.

Environment variables and files for a profile are set in [Sandbox Hub](Sandbox-Hub). They need `KEY_VAULTS_SECRET` on the ChatHub container. Shared variables and shared files are visible to every user of that profile through the sandbox. **General instruction**, next to **Add sandbox**, is the shared text every sandbox with the base **Added after the General instruction** builds on, including Sandbox.

The extra instruction in profile settings is the same text as **Edit** on the card. It is added after the General instruction, or used alone when the base is **Only the text below**. **Reset to default** on a card removes it. A saved General instruction stays in effect after an update changes the built-in one, until an admin resets it.

**Prepare image** creates a throwaway sandbox so the server pulls the profile image, waits up to 15 minutes, and deletes that sandbox. The create lifetime is 20 minutes, so `max_sandbox_timeout_seconds` must be at least 1200. The example config uses 3600. The pull runs in the ChatHub process that handled the request.

A private registry login stays in environment variables, named from the server entry:

```yaml
registries:
  - host: registry.example.com
    usernameEnv: REGISTRY_USERNAME
    passwordEnv: REGISTRY_PASSWORD
```

ChatHub sends that login only when the profile image's registry host matches. An image with no registry host, such as `python:3.12`, uses `docker.io`. An unset variable is skipped and the pull has no login. Do not put the password in the file.

A broken profiles file configures no servers, even when `OPENSANDBOX_SERVER_URL` and `OPENSANDBOX_IMAGE` are set. ChatHub logs the error. Without a profiles file, those two variables still define the single `general` sandbox, which is copied into the Hub on first use.

Do not put an API key in the file. A server entry sets `apiKeyEnv` to the name of the ChatHub environment variable that holds that server's key. Omit `apiKeyEnv` only when that server has no key.

### Persistent folders

A profile can give each user a folder that stays on the OpenSandbox host after the sandbox is removed. Admins set it in [Sandbox Hub](Sandbox-Hub). That page is where a user empties their own folder.

The server image must be `opensandbox/server:release-1.1.0` or later, on the Docker runtime. That release creates the named volume the first time it is used. Fast sandboxes reject volumes, and the error names the folder. The default image runs as root and can write the volume. A custom image that does not run as root may not be able to. **Empty** runs `find` in the profile image, so that image needs `find`. If the image is not on the server yet, run **Prepare image** before **Empty**.

The volume has no size quota. It stays on that OpenSandbox host. Moving the profile to another server starts an empty folder there and leaves the old volume behind. Deleting the profile in Sandbox Hub does not delete the volume.

On the OpenSandbox host:

```bash
docker volume ls --filter label=opensandbox.io/volume-managed-by=server --filter name=chathub-
docker volume rm VOLUME_NAME
```

`VOLUME_NAME` is a name from that list.

### A sandbox server on another host

`docker/opensandbox-remote/` is a starting point: OpenSandbox bound to localhost, with Caddy on 443. Caddy requires `OPEN-SANDBOX-API-KEY` and the ChatHub source address on every path. The example profile sets `proxyEndpoint: baseUrl` so execd calls use that HTTPS URL instead of the host the server reports. One OpenSandbox process cannot vary runtime class, egress mode, or Docker `network_mode`. A profile that needs a different value needs its own server.

## Upgrade from the Dify sidecar

Remove the `code-interpreter` service and its `depends_on` entry in the same edit. Compose will not start ChatHub if `depends_on` names a service that is gone.

Delete `SANDBOX_PROVIDER`, `CODE_INTERPRETER_SANDBOX_URL`, and `CODE_INTERPRETER_SANDBOX_API_KEY`. Set the `OPENSANDBOX_*` variables above. There is no provider switch and no rollback flag.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Tool says the sandbox is not configured | Set `OPENSANDBOX_SERVER_URL` and `OPENSANDBOX_IMAGE`, or a valid `SANDBOX_PROFILES_FILE` and a Hub profile with a server and image. A broken profiles file configures no servers. Recreate ChatHub after the change |
| HTTP 401 from the server | `OPENSANDBOX_API_KEY` does not match `OPENSANDBOX_SERVER_API_KEY` |
| HTTP 400 on create, mentioning the maximum timeout | Create TTL is over `max_sandbox_timeout_seconds`. Lower `SANDBOX_TIMEOUT` / `SANDBOX_MAX_TIMEOUT`, or raise the server setting |
| Call timed out | The command ran longer than `SANDBOX_TIMEOUT` (or the model's `timeout`, capped by `SANDBOX_MAX_TIMEOUT`) |
| `ModuleNotFoundError` after the chat went idle | The sandbox was removed. Install again, raise `OPENSANDBOX_SESSION_IDLE_TIMEOUT`, or add the package to the image |
| Background command refused | `OPENSANDBOX_SESSION_IDLE_TIMEOUT=0` (a fresh sandbox every call) |
| Background jobs are turned off | That profile's `jobMaxRuntimeMs` is `0`, or the idle timeout is `0` |
| A job ends as lost | The sandbox was removed before the job finished: no watcher and the idle timeout elapsed, the age cap, or an image or network change. An age cap does not keep the output files. Start the job again |
| A job stops when the sandbox goes idle | The conversation worker is not running (`DISABLE_CONVERSATION_WORKER=1`), or the watch could not be queued. Ask for the result with `getJobResult` before the idle timeout |
| Chinese text copied from a xelatex PDF comes out as the wrong characters | The document uses ctex's default fonts. Compile with `\documentclass[fontset=none]{ctexart}` and `\setCJKmainfont{AR PL SungtiL GB}`. A reportlab PDF (it uses `STSong.ttf`) is the other copyable path |
| A subdirectory file the model made is missing from the chat | More subdirectory files changed than `SANDBOX_MAX_FILE_COUNT`, so none were attached. The model gets their paths and can export the ones you need with `exportFile` |
| Sandbox still listed after a successful call | Expected until the idle timeout. `sandbox_cleanup_failed` means a delete or renew failed; the server TTL still reaps it |
| The model still follows an old instruction after you changed the built-in prompt | A saved **General instruction** in [Sandbox Hub](Sandbox-Hub) is in effect. Open **General instruction**, compare it with the new built-in text, then reset or merge it |
| A profile change in `SANDBOX_PROFILES_FILE` does not appear | Sandbox Hub already has profiles. Edit the profile in [Sandbox Hub](Sandbox-Hub). Server URL, API key variable, and registry logins still come from the file. Recreate ChatHub after those change |
| Prepare image says the preparation did not finish | The ChatHub process stopped during the pull. Run **Prepare image** again |
| Prepare image says the image did not start within 15 minutes | The server did not finish pulling and starting the image in 15 minutes. Check the image name and registry login, then run **Prepare image** again |
| Prepare image fails at once and the server mentions the maximum timeout | Raise `max_sandbox_timeout_seconds` to at least 1200. Prepare image creates a sandbox with a 20 minute lifetime |
