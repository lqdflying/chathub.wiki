# ChatHub

A self-hosted, production-ready AI chat platform — built on [LobeChat](https://github.com/lobehub/lobe-chat), significantly extended for real-world self-hosted deployments.

ChatHub diverged from LobeChat at v3.0.0 and is maintained independently. It ships as a single Docker image targeting PostgreSQL deployments, adds built-in authentication that requires no external OAuth service, ships a broader model bank, and includes utility tools not present upstream.

---

## What's Different from Upstream LobeChat

| Area                         | Upstream LobeChat                | ChatHub                                                                                                                                                  |
| ---------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deployment target            | Vercel / Docker / Desktop        | Docker + PostgreSQL only                                                                                                                                 |
| Versioning                   | v1.x                             | v1.x                                                                                                                                                     |
| Browser login (no OAuth)     | ❌ Not supported                 | ✅ Username/password or token login page built-in                                                                                                        |
| Model bank                   | Upstream releases                | Extended: Claude 4.x, GPT-5.x, Gemini 3.x, Kimi K2.x, MiniMax, DeepSeek                                                                                  |
| Tools Hub                    | ❌ Not present                   | ✅ Built-in (Picbed, API Tester + extensible sidebar)                                                                                                    |
| Picbed                       | ❌ Not present                   | ✅ Image and video hosting with S3, auto URL copy                                                                                                        |
| API Tester                   | ❌ Not present                   | ✅ Browser-based REST API client at `/tools/apitest`                                                                                                     |
| Changelog page               | Enabled                          | Disabled (skips external fetch at build time)                                                                                                            |
| Mobile `Me` help shortcuts   | Changelog, Feedback, User Manual | Removed from `Me`; destinations remain available elsewhere                                                                                               |
| Topic memory / context UX    | Basic rolling summary            | Assistance presets, token auto-compact, manual compact, daily opt-in, debug log, optional archives, **assistant-level memory** with cross-session rollup |
| MCP plugin authentication    | API keys only                    | **OAuth 2.1 auto-discovery** (RFC 9728 + RFC 8414) with popup flow, server-side token storage                                                            |
| Model gear (extendParams) UI | Single generic form              | **Per-provider panels** (Moonshot, MiniMax, Anthropic, OpenAI, DeepSeek) with compact layout; MiniMax request trimming                                   |
| Knowledge Base RAG           | Implicit provider defaults       | **Dedicated external embeddings**, pgvector HNSW search, readiness banner, and document-only ingestion                                                   |
| Chat generation              | In-tab request; closing the tab cancels | **Background worker** in PostgreSQL; closing the tab does not cancel. [Details](Background-Conversation-Generation)                                      |

---

## Features

### Core (inherited from LobeChat)

- Multi-model chat — OpenAI, Anthropic, Google, Moonshot/Kimi, MiniMax, DeepSeek, OpenAI-compatible (custom URL + API key + models), Ollama
- Knowledge base with RAG (file upload, chunking, vector search)
- MCP plugin system with one-click installation
- Multi-user management with NextAuth / OIDC / Clerk
- [Image generation](Image-Generation) (DALL-E, GPT-Image, Gemini Image)
- Chain-of-thought, branching conversations, artifacts support
- TTS / STT voice conversation
- Real-time search integration

### ChatHub Additions

- **Built-in credentials login** — username/password or token login page, no external OAuth service needed
- **Tools Hub** — dedicated sidebar section for utility tools
- **Input Markdown rendering** — enable or disable live composer formatting in **Settings → Common → Chat Appearance**
- **Picbed** — image and video hosting with S3, select/drag/paste upload, auto URL copy
- **API Tester** — full REST API client
- **Extended model bank** — latest Claude, GPT-5.x, Gemini 3.x, Kimi K2.x, MiniMax, DeepSeek
- **Memory and context compaction** — assistant presets, auto-compact, manual compact, daily note, archives, assistant memory
- **Model extension options** — per-provider gear panels (Moonshot, MiniMax, Anthropic, OpenAI, DeepSeek)
- **MCP OAuth 2.1** — auto-discovery, popup flow, server-side token injection
- **Knowledge Base and RAG** — external OpenAI/Cohere/Voyage embeddings, explicit readiness, pgvector indexing, and supported-document filtering. [Setup and behavior](Knowledge-Base-and-RAG)
- **Background conversation generation** — replies continue after you close the tab; Stop and destructive history actions cancel matching work. [Details](Background-Conversation-Generation)
- **Pasted text cards** — large dumps collapse to a compact **PASTED** chip in the composer and a matching card in the topic; the model still receives the full text. [Details](Pasted-Text)
