# Search

Search every topic on the account, and paste an earlier topic into a new chat so the model can use it as background.

## Search topics

On a computer, open **Search** in the left sidebar. On a phone, open **More**, then **Search**.

Type a word or phrase. ChatHub matches topic titles and the text of your messages and assistant replies, across every assistant and group chat on the account. The search box in one assistant's topic list still searches only that assistant.

Two filters sit under the search box:

- **All assistants** limits the results to one assistant or group chat. Leave it empty to search the whole account.
- **From** and **To** limit results to topics whose last activity falls on those dates, including both days. Either date can be left empty. The range uses your local timezone.

You can use the filters without typing a search word. That lists up to 30 matching topics, newest activity first.

Each result shows the title, the assistant or group name, the last activity time, a short snippet when the match is in a message, and the topic id.

- **Open** goes to that topic.
- **Copy ID** copies the topic id.

## Use an earlier topic as background

Every topic already has an id that starts with `tpc_` and then 12 characters.

Copy it in either of these ways:

- In the topic list, open the topic menu and choose **Copy reference**.
- On a search result, choose **Copy ID**.

The address bar while that topic is open is the other form. It looks like `/chat?session=...&topic=tpc_...`.

In a new topic, paste the id or that URL into your message. On that reply and every later reply in this topic, ChatHub loads the referenced topic for the model:

- A short topic is included as the conversation text.
- A long topic uses its compaction summary when one exists, then the messages written after that summary. Without a summary, ChatHub keeps a short beginning and ending and marks the middle as omitted.
- At most three references are used.
- The current conversation takes precedence over the referenced topic.
- A topic you do not own, or that does not exist, is reported as not found. The model is told not to invent that chat.

The referenced text is background for the request. It is not copied into the new topic as messages.

## Continue earlier work with Topic History

Choose a model that supports tool calls. In the chat composer, open
**Extension Tools → Built-ins** and enable **Topic History** for this assistant.
Pasting an ID or URL still works with the tool off.

With the tool on, you can ask the assistant to find a topic by title, message
text, assistant or activity date. If you know the topic ID, paste it and ask
for the exact messages or files you need.

> Find my earlier migration topic. Search it for the network policy, then
> read the original reference file and quote the relevant lines.

The assistant can read the saved summary, search inside the topic, or page
through the conversation including thread replies. No JSON export or upload
is needed. A targeted search uses less context than reading a long topic.

If a browser-run reply pauses for skill approval, you can switch topics and
return to the same tab to continue. The tab keeps up to 64 pending Topic
History results. Reloading or closing it clears those results. Ask the
assistant to read the source topic again if needed.

The tool reads only your account's saved topics and files linked to them.
Retrieved content can be sent to the model you selected. Text uploads,
supported PDF and Office documents, and sandbox outputs can be read directly.
The file size limit defaults to 10 MiB (`SANDBOX_MAX_FILE_BYTES`). If a file
was only mentioned in a message, or exists only in an external service,
the assistant needs access to the original source.
