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
3. Send. ChatHub joins the typed prompt first, then each paste body, with a blank line between them. The typed prompt and each paste body keep their original spacing.

An empty input with only chips is a valid send. Remove a chip with its delete control if you do not want that dump included.

Image and file pastes are unchanged. If the clipboard already contains files, ChatHub does not intercept the plain-text paste as a chip.

### Paste inline instead

Hold **Shift** while using the paste shortcut (`Ctrl+Shift+V` / `Cmd+Shift+V`) to insert the text into the composer instead of creating a chip. ChatHub tracks that shortcut from the keydown, because paste events themselves do not carry Shift. After send, the topic still shows a compact card if the resulting message is large enough.

## Images on a phone

On desktop and mobile, pasted screenshots get names like
`image-A7m4Qz9Kv2Bx.png` so you can tell them apart. ChatHub keeps
descriptive filenames such as `network-diagram.png`.

Pasting an image into the mobile composer attaches it, the same as on desktop.

On iPhone, the **Paste** menu item appears only when the clipboard holds text or a link. A copied screenshot offers nothing to tap, so read the clipboard from the attach menu:

1. Tap the paperclip in the composer toolbar. The toolbar hides while the keyboard is open, so close the keyboard first.
2. Tap **Paste Image from Clipboard**.
3. Tap **Paste** in the prompt iOS shows.

The image appears in the file previews above the input. The menu item is disabled when the current model does not support vision.

> [!NOTE]
> Safari exposes only PNG and SVG clipboard images to web apps. Screenshots are PNG. If a copied photo reports **No image found in the clipboard.**, attach it with **Upload Image** instead.

## Topic

A user message that is 10 or more lines, or 1000 or more characters, is shown as a compact card with a short monospace preview and a **PASTED** badge. That includes a dump you pasted as a chip, a dump you pasted inline with Shift, and any other large user message that already meets the same size threshold. Click the card to open the existing message-detail portal and read the full text.

Edit, copy, retry, and timestamps stay on the usual action row and operate on the full content. Assistant messages are never collapsed this way.

> [!NOTE]
> Pending chips belong to one composer. A dump pasted in the main topic input is not sent from a portal thread, and the reverse is also true. Switching topic or session, switching the open portal thread, or switching account clears chips that have not been sent yet.
