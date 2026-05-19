# Echo AI - Agent Development Guide

## Cursor Cloud specific instructions

### Services overview

| Service | Port | Start command |
|---------|------|---------------|
| PostgreSQL 16 | 5432 | `sudo docker compose up -d postgres` |
| Redis 7 | 6379 | `sudo docker compose up -d redis` |
| Backend (FastAPI) | 8000 | `uv run uvicorn backend.app.main:app --reload --host 0.0.0.0 --port 8000` |
| Frontend (Next.js) | 3000 | `cd frontend && npm run dev` |
| Celery Worker | — | `uv run celery -A backend.app.worker worker --loglevel=info` |

### Startup caveats

- **Docker daemon must be started manually**: Run `sudo dockerd &>/tmp/dockerd.log &` and wait ~3 seconds before using `docker compose`.
- **Alembic migration column width**: The `alembic_version` table must be pre-created with `VARCHAR(128)` for `version_num` because some migration revision IDs exceed the default 32-char limit. If the DB is fresh, run:
  ```sql
  CREATE TABLE alembic_version (version_num VARCHAR(128) NOT NULL, CONSTRAINT alembic_version_pkc PRIMARY KEY (version_num));
  ```
  Then run `uv run alembic upgrade head`.
- **Test database setup**: Backend tests expect a `hamid` PostgreSQL user (trust auth, no password) and a `ai_visibility_test` database. Create them:
  ```bash
  sudo docker exec ai_visibility_postgres psql -U ai_visibility -d ai_visibility_db -c "CREATE USER hamid WITH SUPERUSER PASSWORD '';"
  sudo docker exec ai_visibility_postgres psql -U ai_visibility -d ai_visibility_db -c "CREATE DATABASE ai_visibility_test OWNER hamid;"
  ```
  Then add trust auth for `hamid` before the scram-sha-256 catch-all in `pg_hba.conf`:
  ```bash
  sudo docker exec ai_visibility_postgres sh -c 'sed -i "s|^host all all all scram-sha-256|host all hamid 0.0.0.0/0 trust\nhost all hamid ::0/0 trust\nhost all all all scram-sha-256|" /var/lib/postgresql/data/pg_hba.conf'
  sudo docker exec ai_visibility_postgres su postgres -c 'pg_ctl reload -D /var/lib/postgresql/data'
  ```

### Commands quick reference

| Task | Command |
|------|---------|
| Install Python deps | `uv sync --dev` |
| Install frontend deps | `cd frontend && npm install` |
| Run backend lint | `uv run ruff check .` |
| Run frontend lint | `cd frontend && npx next lint` |
| Run backend tests | `uv run pytest tests/ -v` |
| Run frontend tests | `cd frontend && npx vitest run` |
| Run migrations | `uv run alembic upgrade head` |
| Seed test data | `uv run python backend/scripts/seed_test_data.py` |

### Test credentials

- **Email**: `test@echoai.com`
- **Password**: `password123`
- **Role**: admin / enterprise tier

### Environment files

- Root `.env` → copied from `env.example` (configures DB, Redis, API keys)
- `frontend/.env.local` → copied from `frontend/.env.local.example` (sets `NEXT_PUBLIC_API_URL=http://localhost:8000`)

### Notes

- LLM provider API keys (OpenAI, Anthropic, Perplexity) are optional for local dev; the app starts without them but actual experiment execution requires at least one.
- Stripe keys are optional; billing endpoints degrade gracefully without them.
- The backend login endpoint accepts JSON `{"email": "...", "password": "..."}` not form-encoded data.
- The experiments list endpoint uses `/api/v1/experiments` (no trailing slash); a trailing slash triggers a 307 redirect.
