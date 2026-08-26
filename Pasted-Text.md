# Pasted Text

When you paste a large dump into the composer — logs, terminal output, JSON, or a long single line — ChatHub collapses it into a compact **PASTED** chip. After you send, the topic shows a matching card instead of a full-bleed wall of text. The model still receives the complete text as ordinary message content.

ChatHub does **not** turn the dump into a file attachment. The full paste stays in the message body, so edit, copy, retry, and the message-detail portal all see the original text.

## When a paste collapses

ChatHub collapses the paste when **either** of these is true:

- the text has **10 or more lines**, or
- the text has **1000 or more characters** (including a single long line)

A 9-line snippet stays as normal typed text unless it is also 1000+ characters.

## Composer

1. Type your prompt in the input as usual.
2. Paste the dump. If it hits the threshold, it becomes a removable **PASTED** chip next to any file previews.
3. Send. ChatHub joins the typed prompt first, then each paste body, with a blank line between them.

An empty input with only chips is a valid send. Remove a chip with its delete control if you do not want that dump included.

Image and file pastes are unchanged. If the clipboard already contains files, ChatHub does not intercept the plain-text paste as a chip.

### Paste inline instead

Hold **Shift** while pasting (`Ctrl+Shift+V` / `Cmd+Shift+V`) to insert the text into the composer instead of creating a chip. After send, the topic still shows a **PASTED** card if the resulting message is large enough.

## Topic

A collapsed user message is a compact card with a short monospace preview and a **PASTED** badge. Click the card to open the existing message-detail portal and read the full text.

Edit, copy, retry, and timestamps stay on the usual action row and operate on the full content. Assistant messages are never collapsed this way.

> [!NOTE]
> Switching topic or session, or switching account, clears chips that have not been sent yet.
