# Database

ChatHub uses PostgreSQL exclusively. The browser and installed PWA are clients
of the server API; there is no PGlite, IndexedDB/Dexie, or Electron database
runtime. Old local-edition JSON exports are handled only by the account import
workflow under **Settings -> Storage**.

## pgvector

Knowledge Base semantic retrieval is backed by the PostgreSQL `vector`
extension. For Docker Compose, use `pgvector/pgvector:pg16`; for managed
PostgreSQL, enable pgvector before starting ChatHub. Migration
`0005_pgvector.sql` runs `CREATE EXTENSION IF NOT EXISTS vector`.

Knowledge embeddings use `vector(1024)`. The database has a B-tree index on
the account/provider fingerprint and a partial HNSW `vector_cosine_ops` index
for document-chunk nearest-neighbor search. Cached question vectors are not in
that ANN index. Retrieval orders by cosine distance so PostgreSQL can use
HNSW. See [Knowledge Base and RAG](Knowledge-Base-and-RAG).

Migration `0053_add_rag_embedding_indexes.sql` creates the HNSW index with
regular `CREATE INDEX` because Drizzle runs migrations in a transaction and
PostgreSQL does not allow `CREATE INDEX CONCURRENTLY` there. Reads remain
available during the build, but writes to `embeddings` are blocked until it
finishes. Schedule a maintenance window before upgrading a deployment with a
large embedding table.

## Back up PostgreSQL with Docker

Run this script on the Docker host while ChatHub is online. It uses the
PostgreSQL tools inside the running database container and reads its
`POSTGRES_USER` and `POSTGRES_DB` settings. Check that they point to
ChatHub's database and that the role can connect locally without a password
prompt.

Save the following script as `backup-db.sh` in your deployment directory,
outside the source checkout. It is ready to use if your container is named
`lobe-db`. Otherwise, replace both occurrences of `lobe-db` with the container
name shown by `docker compose ps`.

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077

dir="$(cd -- "$(dirname -- "$0")" && pwd)/backups"
mkdir -p -- "$dir"
tmp=$(mktemp "$dir/chathub_backup_$(date +%Y%m%d_%H%M%S)_XXXXXX.part")
trap 'rm -f -- "$tmp"' EXIT
file="${tmp%.part}.dump"

docker exec lobe-db sh -eu -c '
    user=${POSTGRES_USER:-postgres}
    db=${POSTGRES_DB:-$user}

    # Reject an empty or unrelated database before creating a backup.
    psql -X -w -U "$user" -d "$db" -c "SELECT 1 FROM public.messages LIMIT 0" >/dev/null
    exec pg_dump -w -U "$user" -d "$db" -Fc
' > "$tmp"

# Read the archive without executing any SQL against the live database.
docker exec -i lobe-db pg_restore --file=/dev/null < "$tmp"
mv -- "$tmp" "$file"
printf 'Backup saved to %s\n' "$file"
```

From the deployment directory, run this command whenever you need a backup.

```bash
bash ./backup-db.sh
```

The script prints the path to a compressed `.dump` file in `backups/` beside
the script. It keeps previous backups. The [archive check](https://www.postgresql.org/docs/18/app-pgrestore.html)
reads the dump without restoring it. Test recovery in a separate database.

Keep a protected copy off the host. The [database dump](https://www.postgresql.org/docs/18/app-pgdump.html)
covers one database. Back up PostgreSQL roles, object storage and deployment
secrets, including `KEY_VAULTS_SECRET`, separately.

## Migration System

- Migrations live in `packages/database/migrations/` and are baked into the Docker image
- Drizzle ORM tracks applied migrations via the `drizzle_migrations` table in PostgreSQL
- On a fresh empty DB, all migrations (0000 → latest) run automatically on first container start
- **Never use `bun run db:push` against production** — it bypasses migration tracking

## Migration Safety Net

Every migration that adds a table or column also includes an idempotent `ensure*` helper (`CREATE TABLE IF NOT EXISTS` / `ALTER TABLE ADD COLUMN IF NOT EXISTS`) that runs on every container startup, protecting against journal drift.

Background conversation generation adds migrations `0054`–`0056`
(`conversation_generation_operations`, events, and steps) plus
`ensureConversationGenerationOperations.cjs`. Graphile Worker migrates its own
`graphile_worker` schema; Drizzle does not manage it. See
[Background Conversation Generation](Background-Conversation-Generation).

## `assistant_memory` Column Fix

If the UI shows repeated **Request failed** errors and logs contain `column ... assistant_memory does not exist` (PostgreSQL `42703`), the database never received migration `0043_add_agent_assistant_memory.sql`.

**Fix:**

1. Use a current image tag that includes `0043_add_agent_assistant_memory`, set `DATABASE_URL`, then `docker compose pull` and `docker compose up -d` (add `--force-recreate` for a new container). Check logs for `database migration pass`.
2. Or apply the SQL manually:

```sql
ALTER TABLE agents ADD COLUMN IF NOT EXISTS assistant_memory text;
```

## Migration Troubleshooting

If the database was created or altered outside Drizzle's migration chain, fixing `drizzle_migrations` by hand is error-prone. Prefer: restore from a known-good backup and run the official image entrypoint against it, or export data you need, wipe the Postgres volume, and let a fresh container apply 0000 → latest automatically.

## Development Commands

```bash
bun run db:generate # generate migration SQL from schema changes
bun run db:migrate  # apply migrations locally
bun run db:studio   # open Drizzle Studio
```
