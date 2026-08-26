# ChatHub

A self-hosted, production-ready AI chat platform — built on [LobeChat](https://github.com/lobehub/lobe-chat), significantly extended for real-world self-hosted deployments.

**Current GA is ChatHub 2.0.** ChatHub diverged from LobeChat at v3.0.0 and is maintained independently. It ships as a single Docker image targeting PostgreSQL deployments, adds built-in authentication that requires no external OAuth service, ships a broader model bank, and includes tools and sidecars not present upstream.

---

## What's Different from Upstream LobeChat

| Area                         | Upstream LobeChat                       | ChatHub                                                                                                                                                  |
| ---------------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deployment target            | Vercel / Docker / Desktop               | Docker + PostgreSQL only                                                                                                                                 |
| Versioning                   | v1.x                                    | v2.x (ChatHub; unrelated to upstream)                                                                                                                    |
| Browser login (no OAuth)     | Not supported                           | Username/password or token login page built-in                                                                                                           |
| Chat generation              | In-tab request; closing the tab cancels | Background worker in PostgreSQL; closing the tab does not cancel. [Details](Background-Conversation-Generation)                                          |
| Knowledge Base RAG           | Implicit provider defaults              | Dedicated external embeddings, pgvector HNSW search, readiness banner, and document-only ingestion. [Details](Knowledge-Base-and-RAG)                    |
| Code Interpreter             | Not a first-class sidecar               | Optional DifySandbox sibling for Python that survives tab close. [Details](Code-Interpreter-Sandbox)                                                     |
| Agent Skills                 | Marketplace / different contract        | Globally installed `SKILL.md` bundles with lazy `load_skill`. [Details](Skills)                                                                          |
| Artifacts gallery            | Image workspace only                    | Account-scoped gallery of generated images, including in-chat Image tool output. [Details](Artifacts)                                                    |
| Document conversion          | In-process loaders                      | Optional MarkItDown sidecar for structured Markdown before chunking. [Details](MarkItDown-Sidecar)                                                       |
| Huge pastes                  | Full-bleed composer and topic           | Compact **PASTED** chips in the composer and matching topic cards. [Details](Pasted-Text)                                                                |
| Model bank                   | Upstream releases                       | Extended: Claude 4.x, GPT-5.x, Gemini 3.x, Kimi K2.x/K3, MiniMax, DeepSeek, Zhipu GLM                                                                    |
| Compatible gateways          | Generic OpenAI-compat                   | OpenAI-compatible and Anthropic-compatible with documented cache / auth matrices                                                                         |
| Tools Hub                    | Not present                             | Built-in (Picbed, API Tester, Password Generator + extensible sidebar)                                                                                   |
| Picbed                       | Not present                             | Image and video hosting with S3, auto URL copy                                                                                                           |
| API Tester                   | Not present                             | Browser-based REST API client at `/tools/apitest`                                                                                                        |
| Changelog page               | Enabled                                 | Disabled (skips external fetch at build time)                                                                                                            |
| Mobile `Me` help shortcuts   | Changelog, Feedback, User Manual        | Removed from `Me`; destinations remain available elsewhere                                                                                               |
| Topic memory / context UX    | Basic rolling summary                   | Assistance presets, token auto-compact, manual compact, daily opt-in, debug log, optional archives, **assistant-level memory** with cross-session rollup |
| MCP plugin authentication    | API keys only                           | **OAuth 2.1 auto-discovery** (RFC 9728 + RFC 8414) with popup flow, server-side token storage                                                            |
| Model gear (extendParams) UI | Single generic form                     | **Per-provider panels** (Moonshot, MiniMax, Anthropic, OpenAI, DeepSeek) with compact layout; MiniMax request trimming                                   |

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

#### Chat

- **Built-in credentials login** — username/password or token login page, no external OAuth service needed. [Authentication](Authentication)
- **Background conversation generation** — replies continue after you close the tab; Stop and destructive history actions cancel matching work. [Details](Background-Conversation-Generation)
- **Pasted text cards** — large dumps collapse to a compact **PASTED** chip in the composer and a matching card in the topic; the model still receives the full text. [Details](Pasted-Text)
- **Context Export** — capture the context prepared for the next model request. [Details](Context-Export)
- **Memory and context compaction** — assistant presets, auto-compact, manual compact, daily note, archives, assistant memory. [Details](Memory-and-Context-Compaction)
- **Chat Instruction** — standing user instruction applied across chats for that account
- **Input Markdown rendering** — enable or disable live composer formatting in **Settings → Common → Chat Appearance**

#### Knowledge

- **Knowledge Base and RAG** — external OpenAI/Cohere/Voyage embeddings, explicit readiness, pgvector indexing, and supported-document filtering. [Setup and behavior](Knowledge-Base-and-RAG)
- **MarkItDown sidecar** — optional companion that converts uploads to structured Markdown before chunking. [Details](MarkItDown-Sidecar)

#### Tools

- **Tools Hub** — dedicated sidebar section for Picbed, API Tester, Password Generator. [Details](Tools-Hub)
- **Picbed** — image and video hosting with S3, select/drag/paste upload, auto URL copy
- **API Tester** — full REST API client
- **Code Interpreter sandbox** — Python runs on a DifySandbox sibling, not in the ChatHub image. [Details](Code-Interpreter-Sandbox)
- **MCP OAuth 2.1** — auto-discovery, popup flow, server-side token injection. [Details](MCP-OAuth)
- **MCP library** — Settings page for installed HTTP MCP plugins. [Details](MCP-Management)
- **Agent Skills** — globally installed `SKILL.md` bundles with lazy `load_skill`. [Details](Skills)

#### Media

- **Artifacts gallery** — account-scoped gallery of generated images at `/artifacts`. [Details](Artifacts)
- **Inline SVG diagrams** — themed SVG artifacts plus rendered HTML / SVG / Mermaid code blocks. [Details](Inline-SVG-Diagrams)

#### Providers

- **Extended model bank** — latest Claude, GPT-5.x, Gemini 3.x, Kimi K2.x/K3, MiniMax, DeepSeek, Zhipu GLM
- **Model extension options** — per-provider gear panels (Moonshot, MiniMax, Anthropic, OpenAI, DeepSeek). [Details](Model-Extension-Options)
- **OpenAI-compatible prompt cache** — provider-settings matrix. [Details](OpenAI-Compatible-Cache-Matrix)

#### Ops

- **JSON backup and restore** — versioned account export/import under Settings → Storage. [Details](Data-Backup-and-Restore)
- **PWA** — installable app with separate `any` and `maskable` icons
- **Debug switches** — privacy-safe diagnostics. [Details](Debug-and-Diagnostics)
