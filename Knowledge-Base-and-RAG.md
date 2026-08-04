# Knowledge Base and RAG

ChatHub Knowledge uses real vector retrieval backed by PostgreSQL pgvector and
a dedicated external embedding provider. It does not silently reuse the active
chat model, a chat-provider API key, or `DEFAULT_FILES_CONFIG`.

When no complete embedding provider is available, Knowledge shows a warning
banner. You can still upload and chunk supported documents, but vector
indexing, semantic retrieval, chat RAG, and RAG evaluations do not work until
the provider is configured.

## Requirements

- PostgreSQL with the `vector` extension. The recommended Compose image is
  `pgvector/pgvector:pg16`.
- A complete OpenAI, Cohere, or Voyage embedding configuration.
- A stable `KEY_VAULTS_SECRET` when account-level provider settings are used.

The database stores 1,024-dimensional vectors and uses an HNSW cosine index.
Custom models must return exactly 1,024 finite numeric values for every input.

## Configure for the deployment

Set all three required variables together. `RAG_EMBEDDING_BASE_URL` is optional
and must be a secret-free HTTP(S) API root. Do not place credentials, query
parameters, or fragments in it; authentication belongs in
`RAG_EMBEDDING_API_KEY`.

### OpenAI

```env
RAG_EMBEDDING_PROVIDER=openai
RAG_EMBEDDING_MODEL=text-embedding-3-small
RAG_EMBEDDING_API_KEY=sk-...
# RAG_EMBEDDING_BASE_URL=https://api.openai.com/v1
```

### Cohere

```env
RAG_EMBEDDING_PROVIDER=cohere
RAG_EMBEDDING_MODEL=embed-multilingual-v3.0
RAG_EMBEDDING_API_KEY=...
# RAG_EMBEDDING_BASE_URL=https://api.cohere.com
```

### Voyage AI

```env
RAG_EMBEDDING_PROVIDER=voyage
RAG_EMBEDDING_MODEL=voyage-3.5
RAG_EMBEDDING_API_KEY=...
# RAG_EMBEDDING_BASE_URL=https://api.voyageai.com/v1
```

Recreate or restart the ChatHub container after changing environment variables.
A partial configuration is treated as invalid and keeps the warning visible.

## Configure for one account

Open **Settings -> RAG Provider**. Choose a provider, confirm the model and
optional endpoint, enter its API key, then use **Test connection** before
saving. The API key is encrypted in the account key vault and is never returned
to the browser after save; the password field displays only a saved-key hint.

A complete account configuration takes precedence over deployment variables.
Use **Use environment configuration** to delete the account override and return
to the deployment setting. If an account override is incomplete or invalid,
ChatHub does not silently fall back to the environment; correct it or clear it.
If ChatHub reports that saved credentials cannot be decrypted, restore the
original `KEY_VAULTS_SECRET` before changing RAG settings. Save and clear are
blocked in this state so other provider credentials are not overwritten.

## What appears in Knowledge

Knowledge lists only formats handled by its document loaders:

- PDF, DOCX, PPTX, EPUB, and CSV
- Markdown, HTML, and LaTeX
- plain text and supported text/source-code files

Images, audio, video, legacy DOC, XLS/XLSX spreadsheets, SQLite/database files,
unknown binary files, and archives do not appear. This includes database files
mislabeled as plain text. ZIP may be selected as an upload container, but
ChatHub stores only supported documents extracted from it; the ZIP itself and
unsupported entries are discarded from that Knowledge upload.

**All Files** shows supported documents that are already associated with a
Knowledge Base by default. Turn off **Show content in Knowledge Base** only when
you want to hide those rows from the combined list; this does not delete the
files or remove their Knowledge Base associations. Opening a Knowledge Base
shows the supported documents associated with that specific base.

This filtering does not delete unrelated media. A screenshot sent in a chat
topic remains attached to that topic. Images created in the Image workspace
remain available from **Image** and the durable **Artifacts** gallery.

## Indexing and reindexing

Parsing and embedding are separate tasks. A document is ready for RAG only
when every current chunk has a vector from the active provider identity and the
embedding task completed successfully. Old vectors from another provider,
endpoint, or model are not searched.

Changing provider, endpoint, or model prompts you to **Reindex all documents**
when existing vectors are present. Rotating only the API key does not change
vector identity and does not require reindexing. Returning from an account
override to a different environment provider can also require reindexing.

Re-parsing a document atomically replaces its previous chunks and vectors.
Retrieval considers the nearest candidates, applies a minimum similarity, and
returns a bounded set of relevant chunks to chat. If reindexing is started more
than once for the same file, only the newest task is allowed to keep writing.

## Troubleshooting

### The Knowledge warning remains visible

Open **Settings -> RAG Provider** and inspect the status. Configure all required
fields, or fix all three required environment values and restart the container.
An invalid account override must be corrected or cleared even when the server
environment is valid.

### Test connection fails

Verify the API key, model ID, and base URL. A base URL should be the provider or
compatible API root; ChatHub adds the embedding path. It must not contain URL
credentials, query parameters, or fragments. Custom endpoints must use Bearer
authentication and return the supported provider response shape with
1,024-dimensional vectors.

### A document has chunks but is not retrieved

Check its embedding task status. Reindex after changing provider identity.
ChatHub deliberately excludes partial, failed, and stale-fingerprint vectors.
Low-similarity chunks can also be omitted from a result.

### A document reports that its source file is missing

The database record and Knowledge Base association remain visible so the
failure can be recovered. Upload the same file again. ChatHub detects that the
hash record points to a missing object, uploads a fresh copy, and repairs the
stored reference before parsing resumes. If the document was removed by an
older ChatHub version, upload it again and add it back to the Knowledge Base.

### Migration reports that `vector` is unavailable

The PostgreSQL server does not have pgvector installed. Use
`pgvector/pgvector:pg16` or enable the extension on the managed database, then
restart ChatHub so normal migrations retry. Do not manually mark the failed
migration as complete.

### A picture or spreadsheet disappeared from Knowledge

This is expected: Knowledge is a document-chunking surface. The original file
is not deleted merely because it is filtered from Knowledge. Topic screenshots
remain in their topic; generated images remain in Image and Artifacts.
