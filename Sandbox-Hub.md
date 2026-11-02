# Sandbox Hub

Sandbox Hub (`/sandbox`) is where you turn sandboxes on or off for your account. Each sandbox is a profile: its own tool, instruction, and container. Servers stay in the operator's profiles file. The profile card does not show the server URL, API key, or image.

On desktop, open the sandbox icon in the left sidebar. On mobile, open **More**, then **Sandbox**. The icon and the page appear when at least one sandbox server is configured.

## Turn a profile on or off

1. Open **Sandbox Hub**.
2. Use the switch on a profile. On means that profile can be added to an assistant. Off removes that tool and its instruction from every assistant at once. You do not edit each assistant.
3. In a chat, open the tool picker and enable the profiles that assistant should be able to call. A profile that is off in Sandbox Hub is not in the picker.

The page shows the profile name, description, CPU, memory, network policy, idle time, and server name.

A profile whose server is missing its API key stays listed and cannot run. If that profile is still on, you can turn it off. You cannot turn a broken profile on.

If the list fails to load, the page says so. Retry later. A saved off switch is not treated as on while the list cannot be read.

## Add or edit a profile

Only accounts listed in `SANDBOX_HUB_ADMINS` see these controls. The value is a comma-separated list of user ids or emails. An email matches the account email regardless of case. Recreate the ChatHub container after you change the variable. Setup is [Sandbox (OpenSandbox)](Code-Interpreter-with-OpenSandbox).

**Add sandbox** creates a profile. **Settings** edits one. A blank image, CPU, memory, network, or time limit inherits the matching `OPENSANDBOX_*` value, shown as the placeholder. The id is lowercase letters, digits, and single hyphens, at most 16 characters, and it cannot change later. Move a profile up or down to change tool and prompt order.

`general` cannot be deleted, and neither can the last profile. Deleting any other profile also removes its saved instruction and every user's on/off choice. Running background jobs for that profile are lost. Creating the same id again does not restore that instruction or those choices.

**Prepare image** pulls the profile's current image on its server before the first user call. The page shows preparing, ready, or failed. A large image can take up to 15 minutes. The server must allow a sandbox lifetime of at least 20 minutes (`max_sandbox_timeout_seconds`). Changing the image, network, or server replaces that profile's open containers on the next call.

The extra instruction in settings is part of the starting text. It is not the full instruction users see when a card edit is saved. See the next section.

## Model instructions

Any signed-in user can show a profile's model instruction. Choose **Show model instructions**.

Only Sandbox Hub admins can change it. When `SANDBOX_HUB_ADMINS` is unset, the instruction is read-only and the page says to set it.

1. Open **Sandbox Hub** and choose **Edit instruction**.
2. **Save** replaces that profile's full instruction for every user on this server. The next Sandbox turn uses the new text.
3. **Reset to default**, or saving the starting text again, restores the starting text: the built-in Sandbox instruction, plus the extra instruction from that profile's settings when one is set. It does not restore a later edit of the profiles file.

Do not put secrets in the instruction. Every signed-in user can read it, and the model receives it.

A token such as `{{date}}` is filled in before the model sees it. A value that changes also changes the prompt cache for chats that use that profile.

A later change to the built-in prompt does not replace a saved card edit. Reset the profile, or edit it again, to pick up the new starting text.

The instruction must be non-blank and at most 32 KiB.

## Background jobs

Jobs the model starts with `startJob` are listed on this page, newest first, across conversations. A row shows the status, the first line of the command, the profile, when it started, and the job id.

**Refresh** reloads the list. A running job has **Cancel**. Cancel stops it and keeps the output and files it has produced so far.

Statuses are running, succeeded, failed, timed out, cancelled, and lost. Lost means the sandbox was gone before the job finished.

Turning a profile off stops that profile's running jobs.

The result is not shown here. Ask in the conversation that started the job. Limits and the worker are in [Sandbox (OpenSandbox)](Code-Interpreter-with-OpenSandbox).

## When nothing is listed

The operator has not configured a sandbox, the Hub has no profile that can run, or `SANDBOX_PROFILES_FILE` is invalid. An invalid file configures no servers, even when `OPENSANDBOX_SERVER_URL` and `OPENSANDBOX_IMAGE` are set. Setup is [Sandbox (OpenSandbox)](Code-Interpreter-with-OpenSandbox).
