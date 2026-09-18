# ChatGPT / Codex subscription

Each ChatHub account can click **Sign in with ChatGPT** on Settings → OpenAI and pay OpenAI **chat** from that user's ChatGPT Plus/Pro Codex quota. The API key and proxy fields stay on the same page. Sign-out returns chat to the key.

This is an unofficial Codex client path. Official docs only cover Codex CLI / IDE / desktop. OpenAI can change the public client or endpoints at any time.

## Sign in

1. Open **Settings → OpenAI**.
2. Keep or fill the API key / proxy fields if you still need images, speech, embeddings, or a fallback.
3. Click **Sign in with ChatGPT**.
4. ChatHub shows a device code. Open the ChatGPT device page (the **Open ChatGPT** link) and enter the code.
5. After authorization, the page shows the connected email or plan and the session expiry.

There is no env flag, admin toggle, or CLI login. Only this Settings button starts the flow.

## Quota vs API key

| Surface | While signed in | After sign-out |
| --- | --- | --- |
| OpenAI chat (including background Graphile turns) | Codex / ChatGPT quota | Platform API key or `OPENAI_API_KEY` |
| Images, TTS, STT, embeddings, realtime | Platform API key | Platform API key |
| Knowledge Base / RAG embeddings | Platform / embedding key | unchanged |

While a Codex session is connected, ChatHub does not silently send OpenAI chat to the Platform API. Browser request mode is forced off so refresh tokens never leave the server.

## Limits

- Chat streaming only. Structured object generation and image APIs stay on a Platform key.
- Per-user only. There is no instance-wide shared Plus login.
- Tokens are stored encrypted on the server (`openai_codex_oauth_tokens`). They are never written to `keyVaults` or sent to the browser.
- Model listing while connected uses the Codex catalog (`GET /backend-api/codex/models` with pinned Codex CLI `client_version` `0.154.0`). If that fetch fails, ChatHub shows a small built-in subscription list.

## Re-auth

Sign out from the same Settings card, then sign in again. If refresh fails (`invalid_grant` / reused refresh token), ChatHub disconnects the session and the next OpenAI chat uses the API key.

## Troubleshooting

- **`unsupported_region`** — the ChatGPT account cannot use Codex in that region. Use a Platform API key instead.
- **Expired or reused refresh token** — sign in again. ChatHub will not keep a dead session.
- **Cloudflare / HTML error page** — the Codex backend rejected or challenged the request. Retry later; do not paste tokens into chat.
- **Device code expired** — codes last 15 minutes. Click **Sign in with ChatGPT** again.
- **Chat still bills Platform** — confirm the Settings card still shows connected, then send from a server-reachable session (not a stale client-only tab).

See also [Model Providers](Model-Providers) and official [Codex Authentication](https://developers.openai.com/codex/auth).
