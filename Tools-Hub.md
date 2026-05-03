# Tools Hub

ChatHub includes a dedicated left-sidebar section (Wrench icon) for utility tools, with its own sub-navigation panel.

## Built-in Tools

### Picbed

Image hosting tool at `/tools/picbed`:

- Upload via paste, drag-and-drop, or file select
- Auto-copies URL to clipboard on upload
- Paginated grid view (20 per page) with timestamps
- Lightbox image preview
- S3-backed storage

**Requires S3 environment variables:**
```env
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
S3_ENDPOINT=...
S3_BUCKET=...
S3_REGION=...
```

### API Tester

REST API client at `/tools/apitest`:

- All HTTP methods (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS)
- Auth: None / Bearer Token / Basic Auth
- Request headers editor, body editor with JSON formatter
- Response viewer with status code, timing, pretty-printed JSON, raw toggle
- Stateless — no database required

### Password Generator

Utility at `/tools/password-generator` for generating secure passwords.

## Adding a New Tool

1. Create `src/app/[variants]/(main)/tools/<tool-name>/page.tsx`
2. Add i18n keys to `src/locales/default/tools.ts` + `locales/en-US/tools.json` + `locales/zh-CN/tools.json`
3. Add DB migration SQL in `packages/database/migrations/` + register in `meta/_journal.json`
4. Add tRPC router in `src/server/routers/lambda/` + register in `lambda/index.ts`
5. Add nav entry to `src/app/[variants]/(main)/tools/_layout/Desktop/Nav.tsx`
