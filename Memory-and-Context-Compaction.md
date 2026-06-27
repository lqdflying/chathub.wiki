# Memory & Context Compaction

ChatHub separates **topic-level compaction** from **assistant-level memory**.

## Assistant → Context

Open **Assistant** (pick the agent) → **Context** (session sidebar tab). The form has two titled groups, **Compact** and **Memory**; after edits, click **Save**.

### 1. Compact

Assist preset, token auto-compact, compact threshold, and daily topic note.

- **Assist preset** (Light / Balanced / Rich) — Applies suggested defaults for history limits and summarization in **Assistant → Chat**. You can still override those there.
- **Auto-compact when context is full** — When the local context estimate crosses your threshold, older turns are summarized in the background. **Requires** Limit history messages and Summarize history to be enabled under **Assistant → Chat**.
- **Daily topic note** — Runs the topic-side compaction path at most once per calendar day in this browser (per session/topic key in storage). This is **not** the same as assistant-level memory.

### 2. Memory

Stored-summary behavior and assistant-memory automation.

- **Topic snippets** — When on, stores short snippet text on each topic so the model can reuse prior summaries.
- **Periodic assistant memory merge** — At most once per UTC day per browser (`localStorage`), runs the same merge as Generate assistant memory from topics when the UI is idle.

### 3. Assistant memory (all chats)

Persistent notes for this assistant across every chat/topic that uses it. The text is stored in PostgreSQL and injected into requests.

- **Save assistant memory** after manual edits.
- **Generate assistant memory from topics** calls the system history-compress model, merges prior assistant memory with topic compaction summaries from all sessions linked to this agent, then overwrites this box.
- If the button does "nothing useful," topics likely have no `historySummary` yet: enable compression under **Assistant → Chat**, chat or compact from the green token badge until summaries exist.

### 4. Current topic compaction (this session)

Read-only preview of the active topic's rolling summary; it changes when you switch topics.

## Short Setup Path

**Assistant → Chat** → turn on **Limit history** + **Summarize history** → chat (or compact) until summaries exist → **Assistant → Context** → adjust **Compact** and **Memory** → **Save** → optional **Save assistant memory** / **Generate assistant memory from topics**.

## Topic Compaction (per topic)

- **Assistant → Chat** includes a **Memory & context** group: assistance level, history limits, auto summary, token auto-compact with configurable threshold (default 0.8), daily topic note (opt-in), and memory archive snapshots.
- **Manual compact** — button in the token popover runs the same summarization path.
- **Token auto-compact** — background check uses the same local token estimate as the token tag; when the ratio exceeds your threshold, older turns are summarized. The estimate includes assistant memory plus enabled archive excerpts so it matches the request context more closely.
- **Daily run** — once per UTC calendar day per session+topic key in browser storage.
- **Debug panel** — after compaction, metadata stores a short log (`memoryDebugLog`) you can expand.
- **Archives** — optional excerpts appended under the history summary block. If an old or malformed archive timestamp cannot be formatted, the excerpt is still kept with an `unknown time` marker.

## Assistant Memory (per agent, cross-session)

- Stored on the agent row as `assistant_memory` (migration `0043_add_agent_assistant_memory.sql`). Injected into chat context **before** the active topic's compaction block.
- **Manual rollup** — **Assistant → Context** → "Generate assistant memory from topics" calls the system history-compress model to merge prior assistant memory with non-empty topic `historySummary` rows from all sessions linked to this `agentId`.
- **Periodic rollup** — optional switch: at most once per UTC day per agent.
- Rollup reads the newest capped set of summarized topics and normalizes the model output into a concise assistant-memory document before saving.
- Rollup **requires** topics to already have compaction summaries; topics without `historySummary` are skipped.
