# Image Generation

ChatHub's **Image** workspace creates and manages AI-generated images at
`/image`. It is available in server-mode deployments when the `ai_image`
feature is enabled.

## Open Image

- On desktop, select **Image** in the left navigation.
- On mobile, select the middle **Image** tab in the bottom navigation.

Discover remains available as a separate desktop action and direct route.

## Create an image

1. Open **Image Settings** and select an available provider and model.
2. Adjust the supported model options and choose an image count from 1 to 50.
3. Enter a non-empty prompt.
4. Select **Generate**.

On desktop, settings stay in the left panel. On mobile, the sliders button in
the header opens settings in a bottom drawer so the workspace remains usable on
small screens.

For signed-in users, ChatHub remembers the selected provider, model, image
count, and any supported Size option and syncs them to the account, so the same
settings follow the user across devices (for example, desktop browser and an
installed mobile app). Changes are saved in the same order they are made, and
the latest account setting takes precedence over older account settings. Browser
settings saved while signed out remain guest-only and are not automatically
copied into an account. Historical browser values from older ChatHub versions
may have been written while another account was active, so assigning them
automatically could copy one user's provider/model choice into another account.
An account without saved image settings therefore starts from current defaults.

When the user is not signed in, these settings are remembered only in the
current browser. Signing out restores any guest settings saved in that browser
before or after using an account; otherwise ChatHub starts from the current
defaults. Signing back in restores only that account's settings. Switching
directly to another account keeps image generation unavailable until both that
account's settings and provider/model configuration are ready. It also clears
the previous account's chat sessions, messages, image history, drafts, and agent
configuration while the new account loads. The new account uses current
defaults when no saved image settings exist, instead of showing or retaining the
previous account's model, count, Size option, enabled models, provider
credentials, or conversation data.

If a saved model or Size option is no longer available, ChatHub uses an
available model and its current defaults instead while retaining a valid saved
image count. A prompt typed while settings are loading is preserved. If enabled
providers, models, or supported options change while the app is open, ChatHub
revalidates the active settings. A disabled model switches to an available
usable model, and options that the updated model no longer supports reset to
that model's current defaults. Models that use width, height, or aspect ratio
instead of a Size option keep those unsaved edits during ordinary image-count
and availability revalidation. Models whose generation settings cannot be
loaded are hidden from Image Settings and skipped when ChatHub chooses a
fallback. If a provider has no usable image models, its model list shows
guidance to review that provider in Settings.

If no usable image model is enabled, Image Settings shows the provider/model
guidance instead of remaining in a loading state. Generation stays disabled
until an image provider and usable model are enabled in Settings. If the
previously remembered model later becomes usable, ChatHub restores it before
choosing another enabled model.

The prompt is trimmed before submission. ChatHub shows an error message and
unlocks the Generate control if topic creation or request submission fails.

## Image topics

Each generation belongs to an Image Topic. Creating an image without an active
topic creates one automatically.

- Desktop shows topics in the right panel.
- Mobile opens **Image Topics** from the list button in the header.

Use topics to switch between generation histories or start a new topic.

## Manage results and reference images

Generation cards provide actions to download or delete an image, copy/apply a
seed when supported, reuse settings, copy a prompt, or delete a batch. These
controls are visible on touch devices and do not require hover.

Models that accept reference images expose add, change, upload-more, and delete
controls in Image Settings. The same controls are keyboard accessible and
remain visible on coarse-pointer devices.

GPT Image 2 reference editing through an OpenAI-compatible provider uses the
model's built-in high-fidelity input handling; ChatHub omits the unsupported
`input_fidelity` request option so reference edits are not rejected for that
field. When a compatible Images API returns base64 output as PNG, JPEG, or
WebP, ChatHub labels the result with the matching format before storing or
displaying it. The current Image Settings panel still offers the existing
preset size controls; flexible custom GPT Image 2 resolutions and additional
output/compression/moderation controls are not yet exposed.

## Retry behavior

If a batch reports an invalid provider API key, correct the provider
credentials and retry. ChatHub submits the replacement first and removes the
failed batch only after the replacement is accepted. If submission fails, the
original batch remains available. The topic is refreshed after every retry
attempt.

## Troubleshooting

| Symptom | Action |
|---|---|
| Image is missing from navigation | Confirm the deployment is running in server mode and the `ai_image` feature is enabled. |
| Generate is disabled | Enter a prompt containing at least one non-whitespace character and confirm an image provider/model is enabled. |
| Generation could not start | Reopen Image Settings and verify the provider, model, credentials, and supported parameters. |
| Invalid API key | Update that provider's API key, then retry the failed batch. |
| Reference image cannot upload | Verify the file type/size and object-storage configuration, then retry. |
| Results do not update immediately | Reopen the Image Topic or refresh the page; retry always requests a batch refresh. |
| Unexpected token '<' or HTML response in server logs | Enable `CHATHUB_IMAGE_DEBUG=1`, recreate the container, submit one image, and check for `chathub-image-debug` dispatch/response events. |

For production-safe server diagnostics, use `CHATHUB_IMAGE_DEBUG=1` as described
in [Debug and Diagnostics](Debug-and-Diagnostics). Response diagnostics sample
the normal internal JSON read without cloning the response stream, and internal
correlation headers are accepted only with the server bearer credential.
Provider identifiers appear only as keyed hashes, and each async request has
one terminal `async_route_settled` outcome. Avoid `DEBUG=lobe-image:*` in
privacy-sensitive environments because legacy namespaces can expose prompts or
URLs.
