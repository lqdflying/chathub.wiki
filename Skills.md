# Agent Skills

ChatHub skills are installable `SKILL.md` instruction bundles. Open Settings ->
Skills to manage them. The page shows installed metadata in the left panel and
the selected skill's source, hash, and activation details in the right panel.

Skills are enabled by default. Operators can hide the Skills settings,
assistant tab, ChatInput picker, and editor skill suggestions with:

```env
FEATURE_FLAGS="-skills"
```

Disabling the interface does not remove installed skills or erase existing
assistant configuration. Re-enable the flag to restore those controls.

## Install a skill

Use **Install from URL** with an HTTPS URL to a raw Markdown file, a GitHub
repository/blob/tree URL, or a configured registry result. GitHub repository
and directory links are resolved to `SKILL.md` automatically. The server does
not follow redirects, rejects URLs with credentials, performs SSRF-safe
fetching, and limits the document to 128 KiB.

The document needs YAML frontmatter with a valid lowercase identifier, a
description, and a non-empty Markdown body:

```md
---
name: concise-skill-name
description: One sentence describing when to use it.
---
Instructions for the model...
```

The installed record includes a SHA-256 content hash. Reinstalling the same
identifier replaces its metadata and body. Uninstall removes the user's copy
and disables that identifier on assistants that used it, so reinstalling it
later does not silently enable it again.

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

## Enable and activate

An installed skill is not automatically active. Open an assistant's Skills tab
and enable the skills that assistant may use. During a turn, choose enabled
skills from the Sparkles picker or use leading slash commands:

```text
/reviewer /summarizer Please inspect this change
```

Recognized commands are removed from the user text and recorded in message
metadata. Unknown commands stay in the text and show a warning. Group turns
apply the same rule across the participating assistants and then keep each
member's activation scoped to that member.

Choosing a skill from the editor slash menu checks it in the Sparkles picker;
it does not insert or rewrite command text in the draft. Manually typed commands
continue to work. Sending a known command by itself with no attachment does
nothing and preserves both the draft and pending skill choices.

Picker choices are kept with the current session, topic, and thread while a
message is being drafted. Switching chats does not carry those choices into the
other draft, and sending clears only the choices for the conversation sent.
Skill activation applies to that user turn; an older turn does not reactivate a
skill on a later message.

ChatHub resolves at most the first 16 distinct, enabled skill activations in a
turn. Additional selections are ignored in their existing order instead of
failing the whole message.

The model also sees a hidden `lobe-skill-loader` builtin whenever the assistant
has enabled skills. It can call `load_skill` with an enabled identifier to load
one full instruction body dynamically. The loader is not shown in the regular
tool list. Its saved chat result contains only a compact loaded marker; the full
instruction body is resolved for the continuation rather than stored in the
conversation.

Only activated skills load their full body. Normal requests read metadata only,
and an enabled but unselected skill cannot change the prompt. This boundary is
implemented in the chat service and `SkillInstructionsProvider`.

## Troubleshooting

- A skill missing from the picker is either not installed, not enabled for the
  current assistant, or has an invalid identifier in its frontmatter.
- A URL install error can indicate a non-HTTPS source, a redirect, a private
  network target, oversized content, invalid frontmatter, or a registry/name
  mismatch.
- Registry search is disabled when `SKILLS_INDEX_URL` is unset. The registry
  endpoint must return JSON over HTTPS.
