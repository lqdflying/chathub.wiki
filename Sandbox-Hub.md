# Sandbox Hub

Sandbox Hub (`/sandbox`) is where you turn the operator's sandboxes on or off for your account. Each sandbox is a profile: its own tool, instruction, and container. The operator defines the profiles. You do not edit the server, image, or API key here.

On desktop, open the sandbox icon in the left sidebar. On mobile, open **More**, then **Sandbox**. The icon and the page appear only when at least one profile can run.

## Turn a profile on or off

1. Open **Sandbox Hub**.
2. Use the switch on a profile. On means that profile can be added to an assistant. Off removes that tool and its instruction from every assistant at once. You do not edit each assistant.
3. In a chat, open the tool picker and enable the profiles that assistant should be able to call. A profile that is off in Sandbox Hub is not in the picker.

The page shows the profile name, description, CPU, memory, network policy, idle time, and server name. It does not show the server URL, API key, or image.

A profile whose server is missing its API key stays listed and cannot run. If that profile is still on, you can turn it off. You cannot turn a broken profile on.

If the list fails to load, the page says so. Retry later. A saved off switch is not treated as on while the list cannot be read.

## When nothing is listed

The operator has not configured a sandbox, or `SANDBOX_PROFILES_FILE` is invalid. An invalid file configures no sandboxes, even when `OPENSANDBOX_SERVER_URL` and `OPENSANDBOX_IMAGE` are set. Setup is [Sandbox (OpenSandbox)](Code-Interpreter-with-OpenSandbox).
