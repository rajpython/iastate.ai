# iastate.ai

AI initiative community platform for Iowa State University.

## Structure

- `apps/web/` — Next.js frontend (chat UI, knowledge pages)
- `apps/api/` — Django REST backend (RAG pipeline, orchestration)
- `apps/ingest/` — Ingestion workers (Celery tasks, scrapers, embeddings)

## Local Development

### Prereqs
- macOS (Apple Silicon)
- Homebrew (package manager)
- Docker Desktop (for Postgres + Redis + MinIO)

### First-time setup
```bash
# Start databases & services
cd infra
docker compose up -d

