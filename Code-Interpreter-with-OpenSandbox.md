# Code Interpreter with OpenSandbox

ChatHub can run Code Interpreter Python on an [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) server instead of DifySandbox. Each conversation gets **its own container with a normal Linux userland**: `subprocess`, `mkdir`, `chdir`, deleting files, and background processes all work. Files go in and out through a real file API. The container is kept between the conversation's runs, so a `pip install` or a file prepared in one call is still there in the next. It is deleted only after the chat has had no Code Interpreter call for a while (30 minutes by default, configurable, e.g. 1 day). While the chat keeps running code, the sandbox stays.

DifySandbox stays the default. Switching is one setting, `SANDBOX_PROVIDER`, and switching back is the same setting. For the Dify setup, see [Code Interpreter Sandbox](Code-Interpreter-Sandbox).

This page describes a **single-host Docker** setup with the standard `runc` runtime, which needs no change to Docker's own configuration. Per-conversation reuse needs a ChatHub image built after `v2.0.12-canary.6`. That tag has OpenSandbox, and it creates a fresh sandbox for every run.

## How it fits together

```text
ChatHub (SANDBOX_PROVIDER=opensandbox)
   |  HTTP, API key, internal Docker network only
   v
OpenSandbox server (container, mounts the Docker socket)
   |  creates one container per conversation on the sandbox network
   v
sandbox container (your Python image + execd injected by the server)
   -> run code -> return files -> kept for the next run -> deleted once the chat goes idle
```

- **ChatHub** finds or creates the conversation's sandbox, sends the code and the conversation files, then collects the files this run created or changed.
- **The OpenSandbox server** creates and deletes sandbox containers, and relays ChatHub's requests into them.
- **The sandbox image** is yours: `python3` plus the libraries runs may import.

## Tested with

| Component | Version |
| --- | --- |
| Host | Linux x86_64 (amd64), Docker Engine 29.5 / 29.6, containerd 2.2, runtime `runc` |
| OpenSandbox server | `opensandbox/server:release-1.1.1-rc.1` (also `release-1.1.0`) |
| execd | `opensandbox/execd:v1.1.0` |
| Sandbox image base | `python:3.12-slim` (Debian 13), Python 3.12 |
| ChatHub | `2.0.12-canary.6` has OpenSandbox and a fresh sandbox per run. Reuse needs an image built after that tag. |

The server version matters. Only 1.1.1 and later support `[docker] publish_host`, which keeps sandbox ports off your public network interfaces. 1.1.1 is a release candidate as of this writing; move to 1.1.1 stable when it is released.

## Before you start

- **A ChatHub image with OpenSandbox support:** `2.0.12-canary.6` or later. Per-conversation reuse is only in a build after `v2.0.12-canary.6`.
- **Root access** on the Docker host.
- **A free subnet** for sandboxes. This guide uses `172.30.0.0/24`.
- **A free host port range** for sandboxes. This guide uses `40000-41000`. Check that no container publishes a port in that range.
- **The name of the Docker network ChatHub uses.** This guide uses `1panel-network` as the example; use yours. The OpenSandbox server must join the same network.

None of the steps restart Docker. Step 6 recreates only the ChatHub service so it reads the new env.

## Step 1: Create the sandbox network

Sandboxes get their own bridge network with inter-container traffic disabled, so one sandbox cannot talk to another directly.

```bash
# Must print nothing: the subnet must not be used by any existing network.
# `|| true` keeps a free subnet (grep exits 1) from stopping the next command.
docker network inspect $(docker network ls -q) \
  --format '{{.Name}} {{range .IPAM.Config}}{{.Subnet}}{{end}}' | grep '172\.30\.' || true

docker network create --driver bridge --subnet 172.30.0.0/24 \
  --opt com.docker.network.bridge.enable_icc=false chathub-sbx

# Expect: icc=false gateway=172.30.0.1 containers=0
docker network inspect chathub-sbx -f 'icc={{index .Options "com.docker.network.bridge.enable_icc"}} gateway={{(index .IPAM.Config 0).Gateway}} containers={{len .Containers}}'
```

If the first command prints a line for a different network, pick another subnet. Then use it everywhere this guide says `172.30.0.0/24` and `172.30.0.1`.

## Step 2: Add the firewall rules

These rules stop sandbox code from reaching your host, the other containers' published ports, other machines on your private network, cloud metadata (`169.254.0.0/16`), and other sandboxes. Sandboxes can still reach the internet. ChatHub works without the rules, but they are strongly recommended.

`iptables` rules are lost on reboot, so install them as a small service that re-applies them at boot and whenever Docker restarts.

```bash
cat > /usr/local/sbin/chathub-sbx-firewall.sh <<'EOF'
#!/bin/sh
# Keep OpenSandbox sandboxes (172.30.0.0/24) away from the host, private
# networks, cloud metadata, and each other. Safe to run repeatedly.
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
Description=Firewall rules for the ChatHub OpenSandbox sandbox network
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

Check:

```bash
systemctl is-enabled chathub-sbx-firewall; systemctl is-active chathub-sbx-firewall   # enabled, active
iptables -S CHATHUB-SBX                                                                # 5 rules
iptables -S DOCKER-USER | grep CHATHUB-SBX                                             # 1 line
iptables -S INPUT | grep 172.30                                                        # 1 line
```

The script assumes Docker's default iptables firewall. `iptables -S DOCKER-USER` must print `-N DOCKER-USER`; if it does not (for example, Docker's nftables backend is enabled), the service fails.

## Step 3: Build the sandbox image

The official `opensandbox/code-interpreter` image does not fit. It ships no numpy, pandas, or matplotlib, and its Python is only on `PATH` through its own startup script. Build ChatHub's recipe instead. It contains:

- `python:3.12-slim`
- pinned data and Office libraries: numpy, pandas, matplotlib, openpyxl, xlrd, python-docx, python-pptx, reportlab, odfpy, pypdf, pillow, requests
- Chinese fonts (WenQuanYi Zen Hei), so charts and PDFs render Chinese text
- `STSong.ttf`, which the Code Interpreter prompt uses for Chinese PDFs

The recipe is the folder `docker/opensandbox-python/` in the ChatHub repository (`Dockerfile`, `requirements.txt`, `matplotlibrc`, `sitecustomize.py`). Until it is merged to `main`, use branch `feat/gpt-6-1-sol`.

```bash
git clone --depth 1 -b feat/gpt-6-1-sol https://github.com/lqdflying/chathub.git /root/chathub-src
docker build -t chathub-sandbox-python:1 /root/chathub-src/docker/opensandbox-python
docker run --rm chathub-sandbox-python:1 python3 -c "import pandas, matplotlib, reportlab; print('image ok')"
docker image inspect chathub-sandbox-python:1 -f '{{.Os}}/{{.Architecture}}'   # must match the host, e.g. linux/amd64
```

To add a Python package, add it to `requirements.txt` and rebuild. This replaces Dify's `python-requirements.txt`.

**Using a registry instead of building on the host:** build anywhere, push to your registry, then pull on the Docker host. The image must already be on the host: OpenSandbox uses a locally present image and only pulls when it is missing, and ChatHub sends no registry credentials, so it cannot pull from a private registry by itself.

```bash
docker login <registry>                      # if the project is private
docker pull <registry>/<project>/chathub-sandbox-python:<tag>
```

If you use a moving tag such as `:latest`, pushing a new image does not reach sandboxes until you run `docker pull` on the host again. The next sandbox after that uses it.

## Step 4: Start the OpenSandbox server

These commands put the files next to your ChatHub `docker-compose.yml`, here `~/chathub`.

**4a. Pull the execd image:**

```bash
docker pull opensandbox/execd:v1.1.0
```

**4b. Server config, `~/chathub/opensandbox/config.toml`:**

```bash
mkdir -p ~/chathub/opensandbox
cat > ~/chathub/opensandbox/config.toml <<'EOF'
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
EOF
```

What the important settings do:

- **`network_mode`**: sandboxes join the network from step 1. Set it explicitly; server 1.1.0 defaults to `host`.
- **`host_ip` / `publish_host`**: sandbox ports are published only on the sandbox network's gateway, not on public interfaces. `publish_host` needs server 1.1.1 or later.
- **No `[secure_runtime]` block**: sandboxes use `runc`. Adding Kata or gVisor later is a server-only change (see *Stronger isolation* below).

**4c. Server env file, `~/chathub/opensandbox.env`:**

```bash
cd ~/chathub
[ -f opensandbox.env ] || { printf 'SANDBOX_CONFIG_PATH=/etc/opensandbox/config.toml\nOPENSANDBOX_SERVER_API_KEY=%s\n' "$(openssl rand -hex 32)" > opensandbox.env; chmod 600 opensandbox.env; }
```

**4d. Add the service to your existing `docker-compose.yml`.** Paste this block under `services:`, indented like the other services. Use the network ChatHub is on, and do not publish a port. The `opensandbox/data` volume keeps each sandbox's renewed expiry when this container is recreated.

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

**4e. Start only the new service:**

```bash
cd ~/chathub
cp docker-compose.yml docker-compose.yml.bak
docker compose config --quiet && echo "compose file OK"
docker compose up -d opensandbox
sleep 5; docker logs chathub-opensandbox 2>&1 | tail -3   # expect: Uvicorn running on http://0.0.0.0:8090
```

Name the service in `docker compose up -d opensandbox`. A plain `docker compose up -d` would also recreate any other service whose file differs from what is running.

## Step 5: Smoke test

This creates one sandbox from your image, runs Python, and deletes it. Set `IMAGE` to your image name.

```bash
docker exec -i -e IMAGE=chathub-sandbox-python:1 chathub-opensandbox python3 - <<'EOF'
import json, os, time, urllib.request
BASE = "http://127.0.0.1:8090/v1"
HDR = {"OPEN-SANDBOX-API-KEY": os.environ["OPENSANDBOX_SERVER_API_KEY"], "Content-Type": "application/json"}
def call(method, url, body=None, timeout=60):
    data = json.dumps(body).encode() if body is not None else None
    return urllib.request.urlopen(urllib.request.Request(url, data=data, method=method, headers=HDR), timeout=timeout)
sid = json.load(call("POST", BASE + "/sandboxes", {
    "image": {"uri": os.environ["IMAGE"]}, "entrypoint": ["tail", "-f", "/dev/null"],
    "timeout": 300, "resourceLimits": {"cpu": "1", "memory": "1Gi"}}))["id"]
execd = f"{BASE}/sandboxes/{sid}/proxy/44772"
try:
    for _ in range(60):
        try:
            if call("GET", execd + "/ping", timeout=5).status == 200:
                break
        except Exception:
            time.sleep(0.5)
    print(call("POST", execd + "/command", {
        "command": "python3 -c 'import pandas, matplotlib; print(\"sandbox ok\")'",
        "cwd": "/tmp", "timeout": 30000}).read().decode())
finally:
    call("DELETE", f"{BASE}/sandboxes/{sid}").read()
    print("deleted", sid)
EOF

docker ps -a --filter label=opensandbox.io/id   # must print only the header line
```

Expected output: a `{"type":"stdout","text":"sandbox ok",...}` event, `execution_complete`, then `deleted <id>`. Do not switch ChatHub until this passes.

## Step 6: Switch ChatHub to OpenSandbox

Add these settings to ChatHub's env file (here `lobe.env`) or its `environment:` block.

| Variable | Value | Required |
| --- | --- | --- |
| `SANDBOX_PROVIDER` | `opensandbox`. **Change** the line if it says `dify`; do not add a second one. | yes |
| `OPENSANDBOX_SERVER_URL` | `http://chathub-opensandbox:8090` | yes |
| `OPENSANDBOX_API_KEY` | **The same value** as `OPENSANDBOX_SERVER_API_KEY` in `opensandbox.env` | yes |
| `OPENSANDBOX_IMAGE` | Your sandbox image, e.g. `chathub-sandbox-python:1` | yes, no default |
| `OPENSANDBOX_MEMORY` | Per-run memory cap, default `2Gi` (`1Gi` is plenty for most runs) | no |
| `OPENSANDBOX_CPU` | Per-run CPU cap, default `1` | no |
| `OPENSANDBOX_READY_TIMEOUT` | Sandbox start budget in ms, default `60000` | no |
| `OPENSANDBOX_EGRESS_ALLOW` | Leave unset. Per-domain allowlists need Docker's default bridge network, not `chathub-sbx`. | no |
| `OPENSANDBOX_SESSION_IDLE_TIMEOUT` | How long a conversation's sandbox is kept after its last run, in ms. Every run restarts it. Default `1800000` (30 min); `86400000` = 1 day. `0` = a fresh sandbox for every run. | no |
| `OPENSANDBOX_SESSION_MAX_LIFETIME` | Leave unset. Optional cap on a sandbox's age in ms, applied even while the chat is active. Default `0` (no cap). | no |

Keep your existing lines:

- **`CODE_INTERPRETER_TIMEOUT` and `CODE_INTERPRETER_MAX_*`** also apply to OpenSandbox. The run timeout defaults to 60 s.
- **`CODE_INTERPRETER_SANDBOX_URL` and `CODE_INTERPRETER_SANDBOX_API_KEY`** are Dify-only. Keep them, so rolling back is a one-line change.

This edits `lobe.env` safely. It makes a backup, avoids duplicate lines, and copies the key across:

```bash
cd ~/chathub
cp lobe.env lobe.env.bak
KEY=$(grep '^OPENSANDBOX_SERVER_API_KEY=' opensandbox.env | cut -d= -f2-)
sed -i '/^SANDBOX_PROVIDER=/d;/^OPENSANDBOX_/d' lobe.env
[ -n "$(tail -c1 lobe.env)" ] && echo >> lobe.env
cat >> lobe.env <<EOF
SANDBOX_PROVIDER=opensandbox
OPENSANDBOX_SERVER_URL=http://chathub-opensandbox:8090
OPENSANDBOX_API_KEY=${KEY}
OPENSANDBOX_IMAGE=chathub-sandbox-python:1
OPENSANDBOX_MEMORY=1Gi
OPENSANDBOX_SESSION_IDLE_TIMEOUT=86400000
EOF
grep -nE '^(SANDBOX_PROVIDER|CODE_INTERPRETER_|OPENSANDBOX_)' lobe.env
```

Use a ChatHub image built after `v2.0.12-canary.6`, then recreate only ChatHub. `v2.0.12-canary.6` gives every run a fresh sandbox. The service is `lobe-chat` here; the README example calls it `chathub`.

```bash
docker compose config --quiet && echo "compose file OK"
docker compose up -d lobe-chat
docker inspect lobe-chat -f '{{range .Config.Env}}{{println .}}{{end}}' | grep -E '^(SANDBOX_PROVIDER|OPENSANDBOX_SERVER_URL|OPENSANDBOX_IMAGE)='
```

A container reads its env file only when it is created, so editing `lobe.env` alone changes nothing until you recreate the service.

## Step 7: Verify

In a chat with Code Interpreter enabled, ask:

> Use the Python tool: plot sin(x) from 0 to 2π, and save a short PDF report about it in Chinese.

You should get a chart and a PDF link. Then check the server log:

```bash
docker logs chathub-opensandbox --since 5m 2>&1 | grep -E '/v1/sandboxes|ERROR|WARNING'
```

A good run looks like this:

| Log line | Meaning |
| --- | --- |
| `POST /v1/sandboxes` → `202` | Sandbox created |
| `GET …/endpoints/44772` → `200` | ChatHub found the sandbox |
| `GET …/proxy/44772/ping` → `502`, then `200` | **Normal.** The first ping lands before the sandbox is listening, and ChatHub retries. |
| `POST …/proxy/44772/files/upload` → `200` | Code and conversation files sent in |
| `POST …/proxy/44772/command` → `200` | Python ran |
| `GET …/files/download?path=…manifest.json` → `200` | ChatHub checked for output files |
| `GET …/files/download?path=…plot_1.png` (and others) → `200` | Output files fetched (only when the code created files) |
| `POST /v1/sandboxes/…/renew-expiration` → `200` | Sandbox kept for the conversation's next run |

Ask a second question in the **same** chat. That run starts with `GET /v1/sandboxes?metadata=chathub-session%3D…&state=Running` → `200` and a `renew-expiration`, and has **no** `POST /v1/sandboxes`: it reused the first run's sandbox. A different chat gets its own sandbox.

`docker ps --filter label=opensandbox.io/id` lists one container per recently used chat. Each disappears `OPENSANDBOX_SESSION_IDLE_TIMEOUT` (1 day with the settings above) after that chat's last run.

## Operations

### Logs and debugging

| What | Command |
| --- | --- |
| Every sandbox request | `docker logs chathub-opensandbox --since 15m` |
| A one-line summary per run in ChatHub | Add `CHATHUB_GENERATION_DEBUG=1` to `lobe.env`, recreate ChatHub, then `docker logs lobe-chat --since 15m 2>&1 \| grep 'chathub-generation-debug:sandbox_'` |
| A sandbox while it runs | `docker ps --filter label=opensandbox.io/id`, then `docker logs -f <name>` |

The ChatHub summary (`sandbox_run_settled`) shows `provider`, `outcome`, `durationMs`, `fileInCount`, and `fileOutCount`, plus `sandboxReused` (this run used the chat's existing sandbox), `sandboxRetired` (an old one was replaced because it reached the optional maximum age, or because its network policy does not match the current settings), and `sandboxLookupFailed` (the lookup failed, so a new one was created). Failures add `failurePhase` (`ready`, `upload`, `run`, or `collect`) and `errorKind`. It never logs code, output, or file names.

Changing `OPENSANDBOX_EGRESS_ALLOW`, or turning the run's network off, replaces that conversation's sandbox on the next Code Interpreter call. A sandbox from an older ChatHub image, which has no policy label, is replaced the same way once a policy is set. Changing the image, CPU, or memory does not replace a sandbox that is already running.

### What carries over between runs

In the same chat (topic, or portal thread), these survive from one Code Interpreter call to the next:

- files in the working directory and anywhere else in the container, except a conversation file of the same name
- packages installed with `pip install`
- background processes

ChatHub copies the conversation's files into the working directory on every run. A file with the same name is replaced by that copy, so deleting an attachment does not stick. Files the chat does not have, including anything installed with `pip`, stay. Only files this run created or changed are sent back to the chat. Older files stay in the sandbox and are not listed again, so a long history does not stop new files from coming back. A run that exits before it can record its outputs does not attach the previous run's files.

Python variables and imports do **not** carry over, because every call is a new Python process. Save intermediate results to files.

A sandbox is removed once the chat has gone `OPENSANDBOX_SESSION_IDLE_TIMEOUT` without a Code Interpreter call. The next call then starts clean, and installs must be repeated. Only Code Interpreter calls count as activity; ordinary chat messages do not restart the timer.

### Cleanup is automatic

Sandbox containers are removed in these ways:

1. **When idle.** After each run ChatHub sets the sandbox to expire `OPENSANDBOX_SESSION_IDLE_TIMEOUT` later (30 minutes by default). Each new run in that chat pushes the expiry out again, so an active chat keeps its sandbox. If no run comes, the server removes the container. The expiry survives an OpenSandbox server restart of the same container, and a recreate of that container when `./opensandbox/data` is mounted at `/root/.opensandbox` (step 4d).
2. **After an infrastructure error.** If an upload, the server, or the command stream fails, ChatHub deletes the sandbox so the next run starts clean. A failing script or a run timeout keeps it.
3. **If ChatHub crashes before the idle renew.** A sandbox created for this run expires `OPENSANDBOX_READY_TIMEOUT` plus `CODE_INTERPRETER_TIMEOUT` plus 120 seconds after it was created (4 minutes with both budgets at 60 seconds). A sandbox this run reused was already renewed, at the start of the run, to the run timeout plus 120 seconds (3 minutes at the 60 second default). The idle timeout is set only after the run finishes.
4. **On server restart.** The server re-reads its own sandboxes (only containers labelled `opensandbox.io/id`) and expires overdue ones. Recreating the server container without the `opensandbox/data` volume drops the renewed expiry. Startup then deletes sandboxes whose label still has the short create lifetime.

**`max_sandbox_timeout_seconds` does not shorten a chat's sandbox.** The server checks it only when a sandbox is *created*. ChatHub creates each sandbox with a lifetime of 240 seconds at the default 60 second ready and run budgets, and extends it with the server's renew call, which ignores the setting, so a 1-day idle timeout works with `max_sandbox_timeout_seconds = 3600`. Keep the setting anyway: it stops any other client from creating sandboxes with long lifetimes. If `CODE_INTERPRETER_TIMEOUT` is raised above 3420000 ms while `OPENSANDBOX_READY_TIMEOUT` stays at 60000, that create lifetime exceeds 3600 seconds and every create returns HTTP 400. Raise `max_sandbox_timeout_seconds`, or remove the line, which disables the check.

An idle sandbox is cheap: about 4 MiB of RAM, no CPU, and about 35 MB of disk plus whatever was installed (measured with server `release-1.1.1-rc.1`). Background processes started by code keep running until the sandbox is removed. A chat that runs code every day keeps the same container and its image; start a new topic, or `docker rm -f` the container, to get a fresh one.

To go back to one throwaway sandbox per run, set `OPENSANDBOX_SESSION_IDLE_TIMEOUT=0`.

Optional daily cleanup of crashed, stopped sandboxes. It touches only OpenSandbox-labelled containers:

```bash
cat > /etc/cron.d/opensandbox-prune <<'EOF'
17 3 * * * root docker container prune -f --filter "label=opensandbox.io/id" --filter "until=1h" >/dev/null 2>&1
EOF
```

### Updating the sandbox image

Rebuild or push the image, then run `docker pull` on the Docker host if you use a registry. The next sandbox uses it; nothing needs restarting. To change the image name, update `OPENSANDBOX_IMAGE` and recreate ChatHub.

### Upgrading the OpenSandbox server

Change the `image:` tag of the `opensandbox` service, then run `docker compose up -d opensandbox`. Keep `opensandbox/execd:v1.1.0` unless the new release notes say otherwise. The `opensandbox/data` volume from step 4d keeps renewed expiry across that recreate. Without the volume, the new container deletes sandboxes that are still labeled with the short create lifetime.

### Rolling back to Dify

```bash
cd ~/chathub
sed -i 's/^SANDBOX_PROVIDER=.*/SANDBOX_PROVIDER=dify/' lobe.env
docker compose up -d lobe-chat
```

The `OPENSANDBOX_*` lines are ignored when the provider is `dify`, and new ChatHub images still contain both providers.

### Removing Dify later

When OpenSandbox has run well for a while, delete the `code-interpreter` service **and** its entry under ChatHub's `depends_on` in the same edit. If `depends_on` still names a service that no longer exists, Compose refuses to start ChatHub.

## Security notes

- **Docker socket.** The OpenSandbox server mounts `/var/run/docker.sock`, which gives it root-level control of the host. Never publish its port 8090. It only acts on containers labelled `opensandbox.io/id`.
- **Unauthenticated sandbox ports.** In Docker mode, each sandbox's internal API (execd) has no token, and the server's proxy route accepts requests without the API key. That is why the server port stays private, `publish_host` keeps sandbox ports off public interfaces, and the step 2 firewall rules block sandbox-to-sandbox traffic.
- **Root inside the sandbox.** Code runs as root inside its container. With `runc`, sandboxes share the host kernel, so a kernel bug could let code escape. The firewall rules, dropped capabilities, `no-new-privileges`, and the process limit reduce the risk.
- **State is per chat.** Runs in one chat share a container until the chat goes idle. Different chats, and different users, never share one: the sandbox is found by a hash of user, agent or group, topic, and thread. Set `OPENSANDBOX_SESSION_IDLE_TIMEOUT=0` for a fresh container per run.

### Stronger isolation (optional)

On a host with KVM, sandboxes can run in lightweight VMs with [Kata Containers](https://github.com/kata-containers/kata-containers): install Kata, register it in Docker's `daemon.json` with `systemctl reload docker` (not `restart`), and add this to `config.toml`:

```toml
[secure_runtime]
type = "kata"
docker_runtime = "kata"
```

ChatHub does not change. This path is documented by OpenSandbox but has not been tested with ChatHub.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Chat says `OPENSANDBOX_SERVER_URL and OPENSANDBOX_IMAGE must both be set` | ChatHub env incomplete, or not recreated | Check `lobe.env`, then `docker compose up -d lobe-chat` |
| `OpenSandbox server rejected the API key` (HTTP 401) | Keys differ, or the server was not recreated after a key change | Make the two keys equal, then `docker compose up -d opensandbox lobe-chat` |
| `OpenSandbox server is unreachable` | ChatHub and the server are not on the same Docker network | Put both on ChatHub's network |
| HTTP 500 when creating a sandbox | Image name typo, or the image is not on the host (private registry) | `docker pull` the image on the host and check `OPENSANDBOX_IMAGE` |
| HTTP 400 when creating a sandbox, mentioning the maximum timeout | `CODE_INTERPRETER_TIMEOUT` plus the ready budget plus 120 seconds is over `max_sandbox_timeout_seconds` | Raise that server setting, or lower the run timeout. With the default 60 second ready budget, the run timeout must stay at or below 3420000 ms |
| `OpenSandbox sandbox was not ready within 60000ms`, `ping` stays `502` | Server cannot reach the sandbox port, or `opensandbox/execd:v1.1.0` is not on the host | Check `host_ip`/`publish_host` = sandbox gateway, `docker pull opensandbox/execd:v1.1.0`, and re-run the firewall service |
| `Code Interpreter sandbox timed out after 60000ms` | The code ran longer than `CODE_INTERPRETER_TIMEOUT` | Raise it, or simplify the code |
| `Process was killed before it finished (it may have run out of memory)` | The run hit `OPENSANDBOX_MEMORY` | Raise it |
| `ModuleNotFoundError` | The library is not in the sandbox image, and the chat went idle (no Code Interpreter call for `OPENSANDBOX_SESSION_IDLE_TIMEOUT`) since it was installed | Ask the model to install it again, raise `OPENSANDBOX_SESSION_IDLE_TIMEOUT`, or add it to `requirements.txt` and rebuild the image |
| Sandbox containers stay up after the chat ends | Expected until `OPENSANDBOX_SESSION_IDLE_TIMEOUT` after the chat's last run | Lower `OPENSANDBOX_SESSION_IDLE_TIMEOUT`, or `0` for no reuse |
| Run succeeds but no files appear | The code saved nothing in its working directory | Ask the model to save files; check `files/download` lines in the server log |

## Reference

- Provider architecture: `openwiki/architecture/sandbox-providers.md` in the ChatHub repository
- OpenSandbox: [secure container runtimes](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md), [single-host network](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/network/single-host-network.md)
