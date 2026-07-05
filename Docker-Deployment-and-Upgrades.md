# Docker Deployment and Upgrades

ChatHub ships as a single Docker image targeting PostgreSQL deployments.

---

## Docker Compose (Quick Start)

```yaml
services:
  chathub:
    image: docker.io/lqdflying/chathub:latest
    depends_on:
      chathub-db:
        condition: service_healthy
    environment:
      - DATABASE_URL=postgres://user:password@chathub-db:5432/postgres
      - DATABASE_DRIVER=node
      - KEY_VAULTS_SECRET=<your-secret>
      - NEXTAUTH_SECRET=<your-secret>
      - NEXTAUTH_URL=https://your-domain.com
      # LLM API keys:
      # OPENAI_API_KEY=...
      # ANTHROPIC_API_KEY=...
      # MOONSHOT_API_KEY=...
      # MOONSHOT_PROXY_URL=https://your-moonshot-compatible-host/v1
      # MINIMAX_API_KEY=...
      # DEEPSEEK_API_KEY=...
      # OpenAI-compatible gateway:
      # OPENAICOMPATIBLE_API_KEY=...
      # OPENAICOMPATIBLE_PROXY_URL=https://your-host/v1
      # Anthropic-compatible gateway:
      # ANTHROPICCOMPATIBLE_API_KEY=...
      # ANTHROPICCOMPATIBLE_PROXY_URL=https://your-host
      # ANTHROPICCOMPATIBLE_AUTH_MODE=bearer  # or 'api-key' (default)
    ports:
      - '3210:3210'

  chathub-db:
    image: postgres:16
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: postgres
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U user -d postgres']
      interval: 5s
      timeout: 5s
      retries: 5
```

---

## Environment Variables

### Required

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `DATABASE_DRIVER` | Always `node` |
| `KEY_VAULTS_SECRET` | Encryption key for stored secrets |
| `NEXTAUTH_SECRET` | NextAuth session encryption key |

### Auth (at least one required)

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_ENABLE_NEXT_AUTH` | Enable NextAuth (set to `1`) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Enable Clerk auth |
| `AUTH_TOKEN` | API Bearer token |

The container refuses to start without at least one of these configured.

### LLM API Keys

| Provider | Env |
|---|---|
| OpenAI (GPT) | `OPENAI_API_KEY` |
| Anthropic (Claude) | `ANTHROPIC_API_KEY` |
| Google (Gemini) | `GOOGLE_API_KEY` |
| Moonshot (Kimi) | `MOONSHOT_API_KEY` + optional `MOONSHOT_PROXY_URL` |
| MiniMax | `MINIMAX_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| OpenAI-compatible | `OPENAICOMPATIBLE_API_KEY` + `OPENAICOMPATIBLE_PROXY_URL` |
| Anthropic-compatible | `ANTHROPICCOMPATIBLE_API_KEY` + `ANTHROPICCOMPATIBLE_PROXY_URL` + optional `ANTHROPICCOMPATIBLE_AUTH_MODE` |
| Ollama | auto-discovered (set `ENABLED_OLLAMA=0` to disable) |

For the complete provider/env map (Azure, Bedrock, OpenRouter, and 40+ others), see `src/envs/llm.ts`.

### Credentials Login (optional)

```
NEXT_PUBLIC_ENABLE_NEXT_AUTH=1
NEXT_AUTH_SSO_PROVIDERS=credentials
AUTH_CREDENTIALS_USERNAME=admin
AUTH_CREDENTIALS_PASSWORD=your-strong-password
AUTH_TOKEN=your-secret-token
AUTH_SESSION_MAX_AGE_DAYS=7
```

### S3 (Picbed tool)

```
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
S3_ENDPOINT=...
S3_BUCKET=...
S3_REGION=...
```

---

## Volume Management

The PostgreSQL data directory should be mounted to a persistent volume:

```yaml
volumes:
  - ./data/postgres:/var/lib/postgresql/data
```

Back up this directory before major upgrades. The application image is stateless; all user data (conversations, settings, uploaded files, OAuth tokens) lives in PostgreSQL.

---

## Database Migrations

Migrations run automatically on container startup via `scripts/migrateServerDB/docker.cjs`. Drizzle ORM applies pending migrations from `packages/database/migrations/`.

### Migration Safety Net

Every migration that adds a table or column also has an idempotent `ensure*` helper. These `CREATE IF NOT EXISTS` / `ALTER TABLE ADD COLUMN IF NOT EXISTS` queries protect against **journal drift** -- deployments where the `__drizzle_migrations` table records a migration as applied but the actual DDL never executed (failed build, restored DB backup, partial transaction).

Relevant files:
- `scripts/migrateServerDB/docker.cjs` -- orchestrates migrate + ensure calls
- `scripts/migrateServerDB/ensure*.cjs` -- individual safety-net helpers
- `Dockerfile` -- copies ensure helpers into `/app/`

These helpers are safe to run on every startup regardless of migration journal state.

---

## Upgrade Procedure

1. **Back up your PostgreSQL volume** before upgrading.
2. Pull the new image: `docker pull docker.io/lqdflying/chathub:latest`
3. Update your `docker-compose.yml` if needed (check release notes for env var changes).
4. Restart: `docker compose up -d`
5. Check logs: `docker compose logs chathub` -- verify migrations ran without errors.

Migrations run on every container start, so schema changes are applied automatically.

### Version Pinning (Recommended)

Pin to a specific version for production:

```yaml
image: docker.io/lqdflying/chathub:v1.0.0
```

Then upgrade by changing the tag and restarting. This avoids surprises from `:latest`.

---

## Migration Troubleshooting

### Migration failed / partial state

If migrations fail mid-way:
1. Check `docker compose logs chathub` for the Drizzle error.
2. The `ensure*` helpers run after migrations and will create any missing tables/columns regardless of journal state.
3. Restart the container -- the safety-net queries are idempotent.

### Container won't start

Check:
- `DATABASE_URL` is reachable from the container
- PostgreSQL healthcheck passes (`pg_isready`)
- At least one auth method is configured (container refuses to start without it)

### Docker build failures (dev)

If you encounter "No space left on device" during Docker builds, free runner disk before building:

```bash
docker system prune -af
```

---

## Healthcheck

```yaml
healthcheck:
  test: ['CMD-SHELL', 'pg_isready -U user -d postgres']
  interval: 5s
  timeout: 5s
  retries: 5
```

---

## GitHub Actions (CI)

Docker images are built by `.github/workflows/docker-release.yml` on tag pushes:

- `v*.*.*` → pushes `lqdflying/chathub:X.Y.Z` and `:latest` (GA only)
- `v*.*.*-canary.*` → pushes `lqdflying/chathub:X.Y.Z-canary.N` (does not touch `:latest`)

The workflow frees unused runner disk before building to avoid space issues.
