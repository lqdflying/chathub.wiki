# Memory & Context Compaction

ChatHub separates **topic-level compaction** from **assistant-level memory**.

## Assistant → Memory

Open **Assistant** (pick the agent) → **Memory**. The page combines the assistant-memory controls with two titled settings groups, **Compact** and **Memory**.

The **Enable assistant memory** switch is the master control for that assistant. When it is off, ChatHub does not inject fixed or dynamic memory, run memory rollups, or offer the model's memory tools. The remaining compaction settings still work independently.

### 1. Compact

Assist preset, token auto-compact, and compact threshold.

- **Assist preset** (Light / Balanced / Rich) — Applies suggested defaults for history limits and summarization in **Assistant → Chat**. You can still override those there.
- **Auto-compact when context is full** — When the local context estimate crosses your threshold, older completed turns are summarized in the background. The threshold is the start level; compaction targets 20 percentage points below it (the default 80% threshold targets 60%). **Requires** Limit history messages and Summarize history to be enabled under **Assistant → Chat**. Independent of the memory dream.

### 2. Memory

Stored-summary behavior and the scheduled memory dream.

- **Topic snippets** — When on, stores short snippet text on each topic so the model can reuse prior summaries.
- **Daily memory dream** — Server-side schedule (Off / Daily / Weekly plus a UTC time, and a UTC weekday when Weekly). At the configured UTC time, ChatHub reads topic summaries that were **active on the previous UTC calendar day** and learns how you work with this assistant (tone, format, tool habits, standing preferences) into **dynamic memory**. It is not a recap and it does not compact topics. The browser does not need to be open. There is no Run now on this group — use Dynamic memory **Regenerate** for a manual full refresh.

### 3. Fixed memory

User-curated facts, preferences, and standing instructions that remain available across every chat with this assistant.

- Use **Add memory** to create one entry, or edit and delete individual cards. Entries are numbered automatically and renumbered after deletion.
- Use **Edit** for the raw document view when you need free-form Markdown. Saving that view also normalizes numbered entries without changing free-form lines.
- In a normal one-to-one chat, the model can add, correct, or remove fixed-memory entries when appropriate. These memory actions are hidden from the plugin picker and are not offered for group/member requests.
- Ask the assistant explicitly to forget something when you want it removed. The model verifies the current entry before an update or deletion so a stale number cannot overwrite the wrong memory.

### 4. Dynamic memory

Durable facts extracted from topic compaction summaries. ChatHub maintains this tier incrementally and avoids copying information already present in fixed memory.

- **Regenerate** reads new or changed topic summaries across sessions linked to this assistant. It may report no changes when nothing new is durable enough to keep.
- **Restore previous** swaps in the one saved prior version, so using it again can redo the replacement.
- You can also edit and save the text directly, copy it, or clear it.
- If **Regenerate** has nothing useful to process, enable **Limit history messages** and **Summarize history** under **Assistant → Chat**, then chat or use **Compact now** from the token badge until topic summaries exist.

### 5. Current topic summary

Topic compaction is scoped to the topic rather than the assistant settings. Open its read-only viewer from the token-badge popover for the active topic, or from a summarized topic's menu. The viewer includes the summary, model tag, and copy/export action.

### Token badge: next request vs topic

The chat-input token badge popover (**Context usage & compaction**) reports a **next request estimate**, not the size of everything visible in the topic:

- **Next request estimate / Total Used** — tokenizer estimate of what the **next** model call will carry (instructions, tools, memory, history summary wrapper, sliced chat messages, draft, and in-flight Knowledge Base). The small **Used N** chip uses this number. Chat Messages stays roughly flat once the history window is full; that is expected.
- **History window** — how many topic messages are included vs dropped (by compaction cursor or history limit), the **configured history limit** (your saved setting), an optional **large-context expanded to N** suffix when the runtime effective cap exceeds that configured value, a **topic chat estimate** so growth is still visible, last compaction status, and a warning when older turns are excluded without a usable summary.
- **Most recent reported cache** — cached tokens divided by **all provider-reported input** from the latest assistant reply in this topic that included cache fields. Durable (background) turns persist those counters **flat** on the assistant message metadata, the same shape as a browser turn. Older rows that stored `{ usage: { … } }` are still read. Tool-loop grouping, when applied, copies the same fields onto `usage` / children. A newer completed reply that reports only totals does **not** replace a previous cache-bearing rate. If no reply reported cache counters, the block shows **0% hit** / **provider reported** against that reply's total input. The help icon explains that this is not the next-request estimate above it and names the model that reported the cache; the status line itself stays `99.2% hit · working · 18,432 / 18,579` without a `from <model>` suffix.

If no reply in the topic has reported cache counters yet, the block shows **No provider telemetry yet**. A first Anthropic write-only turn can show **0% hit** / **no hit yet** while cache is being created. This popover rate is also separate from the OpenAI-compatible [cache probe matrix](OpenAI-Compatible-Cache-Matrix) and from per-bubble generation details.

**Compact now** and **View topic summary** still run topic compaction; they do not reset or recompute the reported cache rate.

## Short Setup Path

**Assistant → Memory** → leave **Enable assistant memory** on → add any fixed facts → adjust **Compact** and **Memory** → **Save**. For dynamic memory, also enable **Limit history messages** + **Summarize history** under **Assistant → Chat**, create or compact some topic history, then use **Regenerate**.

## Topic Compaction (per topic)

- **Assistant → Chat** includes history limits, auto summary, and (on the Memory tab) token auto-compact with a configurable high watermark (default 0.8). The low watermark is always 0.2 lower. The memory dream is a separate server schedule and does not compact topics.
- **Manual compact** — the button in the token popover runs the same incremental summarization path and reports whether it compacted, had nothing eligible to compact, failed, or could not reach the target.
- **Summarizer model** — compaction uses **Settings → System Agent → History Compress**, not the model you are chatting with. The default is GPT-5 mini. The summary output cap scales with Assist preset (**minimal** ~400, **balanced** ~600, **rich** ~800 tokens). ChatHub gives listed thinking models extra completion budget and, where the vendor documents it, turns thinking off (Anthropic, DeepSeek V4, Moonshot/Zhipu thinking-type APIs) or uses the lowest documented GPT-5 effort. Custom or unlisted History Compress models get the same extra budget without inventing vendor-specific fields. ChatHub never copies hidden reasoning into the stored topic summary. Durable message translation is **not** capped by that summary limit.
- **Empty summaries** — if the summarizer still returns no visible text, a **background** compaction job fails once instead of retrying the same request eight times. Pre-send compact in the browser reports a failed compaction and leaves history unchanged. See [Background Conversation Generation](Background-Conversation-Generation).
- **Pre-send history overflow** — before a server-mode send enqueues a durable job or builds a browser request, ChatHub runs **message_count** compaction when the history window would drop settled turns, then **token_threshold**. That compaction is scoped to the conversation being sent, so opening another topic while auto-create-topic is in flight still summarizes the new topic's history rather than the one you just opened. Auto-create-topic sends create (or resolve) the topic first, compact that history, then enqueue so the first topic request is not truncated without a summary. If you switch to another assistant session while topic creation is still in flight, ChatHub still hydrates the created topic in the source session (scoped refresh + local pin) and uses that session's assistant settings for compaction. Topic creation uses a stable client topic id (`clientId`) scoped to the account, source session/group, and clear fence so a committed create can be retried after a lost response without duplicating Default Topics or reusing another session's identity. If topic creation fails before a topic id exists, ChatHub restores the editor and shows a send error. If creation already committed, the send continues against that topic (including a generated title instead of leaving **Default Topic**). If the topic cannot be loaded for compaction after create, the send is blocked instead of enqueueing uncovered history. After compaction, ChatHub re-checks account ownership and conversation-clear fences before the server mutation; switching topic or session alone does not cancel the send. Post-send `message_count` remains as catch-up. Both pre-send paths honor **Stop** and process at most three summary batches before the send continues.
- **Large context windows** — when the active model card is at least 128k tokens, ChatHub may **expand** (or temporarily disable) the message-count truncate while the approximate next-request chat payload still fits under about 55% of the window after fixed overhead (system role, tools, assistant memory, wrapped history summary, activated skill XML) plus per-user input-template expansion on included chat rows **and the unsent editor draft or a pending file-only send** (the same `{{text}}` template the request will apply). The token popover's **included of topic** line counts persisted topic rows only (not the synthetic draft row). Small windows keep the configured history limit. Compaction still runs when overflow appears.
- **Token auto-compact** — reacts when the local token estimate or conversation changes; it does not repeatedly poll an unchanged chat. The 80% (configurable) high-watermark gate applies **only** to this token-threshold path. It compares a client estimate of the **sliced request** (system role, tools, memory, summary, sliced history, input) to the active chat model's `contextWindowTokens` card — not the full topic against the vendor's advertised window. OpenAI-compatible cards are forced to 258k. `message_count` and **Compact now** ignore that 80% gate and can compact a short chat. At the high watermark it summarizes the oldest completed turns needed to target the low watermark. The estimate includes assistant memory plus enabled archive excerpts so it matches request context more closely. Guarded **background** compact (token auto-compact after send) can finish after you close the tab. See [Background Conversation Generation](Background-Conversation-Generation).
- **Why did it compact early?** — set `CHATHUB_COMPACTION_DEBUG=1` on the container and recreate it (no image rebuild). Then filter Axiom for `debug_namespace=chathub-compaction-debug`. `planner_settled` records `trigger`, `status`, `reason`, `ratio`, `maxTokens`, window counts (`topicMessageCount`, `effectiveHistoryCount` as the history-limit setting, `excludedByHistoryCount`), `preSendMessageCountCompact`, and the token parts. Dream scheduler events (`dream_scheduler_tick` / `dream_scheduler_settled`, `path=assistant_memory_rollup`) live in the same switch. See [Debug and Diagnostics](Debug-and-Diagnostics).
- **Daily memory dream** — runs on the server at the configured UTC time (no open browser). It reads yesterday's active topic summaries only. After Daily topic note was removed, `planner_settled` with `trigger=scheduled` on a topic path is a regression.
- **Scope** — topic compaction and topic-summary injection run only in regular topic chats. Group chats, active threads, and portal threads keep their own raw scoped history and do not use a regular topic summary; assistant-wide memory still applies. The portal token popover does not show the manual button.
- **Raw history** — compaction does not delete messages. A per-topic cursor records which completed turns are represented by the rolling summary, and only newer messages are merged on the next run.
- **Protected content** — the latest user turn and any unresolved assistant/tool continuation remain verbatim. If that protected context plus fixed instructions is already above the low watermark, the result is reported as target unreachable.
- **Long tool continuations** — history limiting stays anchored to the latest user turn. In the pathological case where its assistant/tool tail exceeds 20 messages, ChatHub keeps the newest 20 so the active tool loop retains its latest results.
- **Stop and send ordering** — Stop cancels pre-send compaction as well as generation. A cancelled compaction does not leave its new summary active, and server-mode sends create the assistant placeholder only after the compaction attempt settles without cancellation and the conversation is still current. Stop in a portal thread is scoped to that portal thread and does not cancel main-chat compaction for the same topic.
- **Debug panel** — after compaction, metadata stores a short log (`memoryDebugLog`) with the trigger, result, high/low watermarks, estimates, and compacted-through message ID.
- **Archives** — optional excerpts appended under the history summary block. Identical snapshots are deduplicated. If an old or malformed archive timestamp cannot be formatted, the excerpt is still kept with an `unknown time` marker.
- **Edits, deletes, and retries** — changing or removing history already represented by the cursor clears the derived topic summary and snippets. A later run rebuilds them from the retained raw history.

## Assistant Memory (per agent, cross-session)

- Each assistant has separate **fixed** and **dynamic** memory stored in PostgreSQL. Both are injected before the active topic's compaction summary when the assistant-memory master switch is on.
- Fixed memory changes only through user or model memory actions. Automatic rollups treat it as context and do not rewrite it.
- Manual **Regenerate** processes the newest capped set of topic summaries, remembers per-topic progress, and retries transient failures with backoff. Topics without a summary are skipped. It is a single-flight browser job for that assistant: it continues if you open another session, and an account switch cancels it.
- The scheduled **Daily memory dream** is a separate Graphile job. It runs on the server at the configured UTC time and does not share the Regenerate lock. It only reads topic summaries that were active on the previous UTC calendar day.
- Dynamic memory keeps one previous-version backup for **Restore previous**. A successful no-change run does not replace the document.
