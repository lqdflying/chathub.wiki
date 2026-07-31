# Memory & Context Compaction

ChatHub separates **topic-level compaction** from **assistant-level memory**.

## Assistant → Context

Open **Assistant** (pick the agent) → **Context** (session sidebar tab). The form has two titled groups, **Compact** and **Memory**; after edits, click **Save**.

### 1. Compact

Assist preset, token auto-compact, compact threshold, and daily topic note.

- **Assist preset** (Light / Balanced / Rich) — Applies suggested defaults for history limits and summarization in **Assistant → Chat**. You can still override those there.
- **Auto-compact when context is full** — When the local context estimate crosses your threshold, older completed turns are summarized in the background. The threshold is the start level; compaction targets 20 percentage points below it (the default 80% threshold targets 60%). **Requires** Limit history messages and Summarize history to be enabled under **Assistant → Chat**.
- **Daily topic note** — Runs the topic-side compaction path at most once per calendar day in this browser (per account/session/topic key in storage). This is **not** the same as assistant-level memory.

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

- **Assistant → Chat** includes a **Memory & context** group: assistance level, history limits, auto summary, token auto-compact with a configurable high watermark (default 0.8), daily topic note (opt-in), and memory archive snapshots. The low watermark is always 0.2 lower.
- **Manual compact** — the button in the token popover runs the same incremental summarization path and reports whether it compacted, had nothing eligible to compact, failed, or could not reach the target.
- **Token auto-compact** — reacts when the local token estimate or conversation changes; it does not repeatedly poll an unchanged chat. At the high watermark it summarizes the oldest completed turns needed to target the low watermark. The pre-send path processes at most three summary batches before allowing the send to continue; its cursor covers only processed batches, so another run resumes from the next unsummarized turn. The estimate includes assistant memory plus enabled archive excerpts so it matches request context more closely.
- **Daily run** — once per UTC calendar day per account+session+topic key in browser storage. Unresolved sign-in state does not write the marker.
- **Scope** — topic compaction and topic-summary injection run only in regular topic chats. Group chats, active threads, and portal threads keep their own raw scoped history and do not use a regular topic summary; assistant-wide memory still applies. The portal token popover does not show the manual button.
- **Raw history** — compaction does not delete messages. A per-topic cursor records which completed turns are represented by the rolling summary, and only newer messages are merged on the next run.
- **Protected content** — the latest user turn and any unresolved assistant/tool continuation remain verbatim. If that protected context plus fixed instructions is already above the low watermark, the result is reported as target unreachable.
- **Long tool continuations** — history limiting stays anchored to the latest user turn. In the pathological case where its assistant/tool tail exceeds 20 messages, ChatHub keeps the newest 20 so the active tool loop retains its latest results.
- **Stop and send ordering** — Stop cancels pre-send compaction as well as generation. A cancelled compaction does not leave its new summary active, and server-mode sends create the assistant placeholder only after the compaction attempt settles without cancellation and the conversation is still current. Stop in a portal thread is scoped to that portal thread and does not cancel main-chat compaction for the same topic.
- **Debug panel** — after compaction, metadata stores a short log (`memoryDebugLog`) with the trigger, result, high/low watermarks, estimates, and compacted-through message ID.
- **Archives** — optional excerpts appended under the history summary block. Identical snapshots are deduplicated. If an old or malformed archive timestamp cannot be formatted, the excerpt is still kept with an `unknown time` marker.
- **Edits, deletes, and retries** — changing or removing history already represented by the cursor clears the derived topic summary and snippets. A later run rebuilds them from the retained raw history.

## Assistant Memory (per agent, cross-session)

- Stored on the agent row as `assistant_memory` (migration `0043_add_agent_assistant_memory.sql`). Injected into chat context **before** the active topic's compaction block.
- **Manual rollup** — **Assistant → Context** → "Generate assistant memory from topics" calls the system history-compress model to merge prior assistant memory with non-empty topic `historySummary` rows from all sessions linked to this `agentId`.
- **Periodic rollup** — optional switch: at most once per UTC day per agent.
- Rollup reads the newest capped set of summarized topics and normalizes the model output into a concise assistant-memory document before saving.
- Rollup **requires** topics to already have compaction summaries; topics without `historySummary` are skipped.
