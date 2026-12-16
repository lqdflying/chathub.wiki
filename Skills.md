# Agent Skills

ChatHub skills are globally installed `SKILL.md` instruction bundles. Open
Settings -> Skills to install, edit, or remove them. On desktop, select a skill
from the left panel to see its description and source. On mobile, open Skills
from the Settings menu and tap an installed skill to open its details. Internal
content hashes are not shown in either layout.

Skills are enabled by default. Operators can hide the Skills settings and
ChatInput picker with:

```env
FEATURE_FLAGS="-skills"
```

Disabling the interface does not remove installed skills. Re-enable the flag to
restore those controls. Hiding the Skills UI is unrelated to background
conversation generation: the server worker still uses saved selections. See
[Background Conversation Generation](Background-Conversation-Generation).

## Install a skill

Select **Install skill**, then choose one of these sources:

- **Local file** uploads a `.skill` package from your laptop. Packages exported
  by Claude are supported when they contain either `SKILL.md` at the archive
  root or `<skill-name>/SKILL.md`. The archive can be up to 30 MiB and contain
  up to 1024 files; `SKILL.md` itself is limited to 128 KiB.
- **URL** accepts an HTTPS URL to a raw Markdown file, a GitHub
  repository/blob/tree URL, or a configured registry result. GitHub repository
  and directory links are resolved to `SKILL.md` automatically. The server does
  not follow redirects, rejects URLs with credentials, performs SSRF-safe
  fetching, and limits the document to 128 KiB.

Local packages currently import only the instructions in `SKILL.md`. Bundled
scripts, references, assets, and other files are skipped, and ChatHub shows a
warning with the number of skipped files after installation. Skills that depend
on those files may not work as intended; use an instruction-only package or
move the required information into `SKILL.md`.

The document needs YAML frontmatter with a valid lowercase identifier, a
description, and a non-empty Markdown body:

```md
---
name: concise-skill-name
description: One sentence describing when to use it.
---
Instructions for the model...
```

The installed record keeps an internal SHA-256 content hash. Reinstalling the
same identifier replaces its metadata and body. Uninstall removes the user's
copy and its selections from all topics.

If `SKILLS_INDEX_URL` is set on the server, entering at least two search
characters also searches that JSON registry. A registry can be an array or an
object with `skills`, `items`, or `results`, and each result must provide an
identifier, description, and HTTPS source (or GitHub repository/path/ref).
Registry results are metadata-only until installed. Installation is rejected if
the downloaded document's frontmatter `name` does not match the registry
identifier.

Installing byte-identical content under a second identifier is rejected with a
clear conflict message. Source documents that are malformed, unavailable, or
larger than 128 KiB are also reported as actionable install errors.

## Edit a skill

Select an installed skill and use the pencil button. The identifier is fixed,
while the description and Markdown instructions can be edited. Saving validates
the same format and size limits used during installation, preserves the original
source information, and refreshes the installed list.

## Choose skills for a topic

Open the Sparkles button in the desktop or mobile composer. Check up to 16
installed skills. A saved topic keeps the same selection across replies,
threads, reloads and devices. In a group chat, each member sees the same
selection. Before a topic is saved, the selection stays in the current tab.

Every turn includes only the checked skills' names and descriptions. Write
each description to explain when the skill applies. A model with tool support
uses `load_skill` to read matching instructions for the current turn. Models
without tool support see only the descriptions. Typing `/reviewer` sends
ordinary text.

Uncheck a skill to hide it from the model in this topic. To remove it from
your account, use **Settings → Skills → Uninstall**.

## Create or update a skill in chat

Ask a tool-capable model to create a skill, for example “Create a skill
called meeting-notes that lists decisions and owners.” To change an existing
skill, check it first and ask for a new description or revised instructions.

Review the proposal in the conversation. For edits, the preview marks added
and removed lines. You can return to a pending proposal after a reload.

- **Approve creation** adds the skill to Settings. Check it in the composer
  when you want to use it. An existing name cannot be overwritten.
- **Approve update** changes the installed skill for all topics that use it.
  The follow-up reads the saved instructions automatically while the skill
  stays checked. Later turns load the latest instructions on demand.
- **Reject** closes the proposal without changing your skills.

After approval or rejection, the assistant replies in the same conversation.
If a turn contains several proposals, it waits for the last decision. Acting on
an older proposal leaves a newer turn alone. You can ask about a previous
decision without repeating the edit request.

If the skill changed while you were reviewing it, request a fresh proposal.
The model cannot approve its own changes or uninstall a skill.

## Troubleshooting

- A skill missing from the picker is either not installed, still loading, or
  hidden because the Skills feature flag is disabled.
- A `.skill` upload error can indicate an invalid ZIP package, an unsafe archive
  path, a missing or duplicate `SKILL.md`, a folder/frontmatter name mismatch,
  invalid UTF-8, or an archive or instruction file over its limit.
- A URL install error can indicate a non-HTTPS source, a redirect, a private
  network target, oversized content, invalid frontmatter, or a registry/name
  mismatch.
- Registry search is disabled when `SKILLS_INDEX_URL` is unset. The registry
  endpoint must return JSON over HTTPS.
