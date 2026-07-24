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
| Generate is disabled | Enter a prompt containing at least one non-whitespace character. |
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
