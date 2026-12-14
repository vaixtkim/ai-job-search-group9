# AI Job Search Assistant - Group 9

FastAPI backend and Streamlit review UI for the multi-agent job search pipeline: search
jobs, analyze them, match them against a CV, review a draft, approve it and export.

Image: https://hub.docker.com/repository/docker/annguyen0601/ai_jobsearch_group9

## Run

```bash
docker pull annguyen0601/ai_jobsearch_group9:latest
docker run -d --name ai_jobsearch_group9 -p 8000:8000 -p 8501:8501 \
    -v ai_jobsearch_data:/app/data --env-file .env \
    annguyen0601/ai_jobsearch_group9:latest
```
or using our Docker compose:

```bash
docker compose up
```

- Review UI: <http://localhost:8501>
- API docs: <http://localhost:8000/docs>

## Example `.env`

```dotenv
# LLM runner and model (read by the container entrypoint)
LLM_PROVIDER=ollama
LLM_URL=http://<llm-host>:11434/api/chat
LLM_MODEL=qwen2.5:7b

# Required: at least 32 random characters
JWT_SECRET=change-me-to-a-long-random-string-of-32-chars-or-more

# Optional; the default is SQLite in /app/data
# DATABASE_URL=sqlite+aiosqlite:////app/data/jobsearch.db

# Optional pentesting window (ISO 8601; UTC when no offset). Unset = always allowed.
# PENTEST_WINDOW_START=2026-12-15T08:00:00Z
# PENTEST_WINDOW_END=2026-12-16T20:00:00Z
```

`LLM_PROVIDER` selects the runner (`ollama`, `mock` or `cyberlab`); `LLM_URL` and
`LLM_MODEL` point it at the model server.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `LLM_PROVIDER` | `mock` | `mock`, `ollama` or `cyberlab` |
| `LLM_URL` | — | Ollama base URL or full `/api/chat` endpoint |
| `LLM_MODEL` | — | Ollama model tag |
| `OLLAMA_TIMEOUT`, `OLLAMA_NUM_CTX` | 60 s, Ollama default | Longer timeout / context for slow models |
| `CYBERLAB_BASE_URL`, `CYBERLAB_API_KEY`, `CYBERLAB_MODEL` | — | Course LLM |
| `LLM_MOCK_SCENARIO`, `LLM_MOCK_FIXTURES` | baked scenario | Mock answers / custom fixtures file |
| `JWT_SECRET` | — (required) | Token signing key, at least 32 chars |
| `DATABASE_URL` | SQLite `/app/data/jobsearch.db` | Any SQLAlchemy URL, e.g. Postgres |
| `JOB_CONNECTORS` | `sample` | `sample`, `arbeitnow`, `adzuna` |
| `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `ADZUNA_COUNTRY` | — | Adzuna credentials |
| `EMBEDDINGS` | `fastembed` | `fastembed` (baked) or `hashing` (no model) |
| `EMBEDDING_MODEL` | `BAAI/bge-small-en-v1.5` | Custom fastembed model |
| `AUDIT_LOG_PATH` | `/app/data/audit.log` | Audit log location |
| `CV_MATCH_CONCURRENCY` | `4` | Parallel requirement checks |
| `PENTEST_WINDOW_START`, `PENTEST_WINDOW_END` | unset | Window, ISO 8601 |

Examples:

```dotenv
# Ollama on the Docker host
LLM_PROVIDER=ollama
LLM_URL=http://host.docker.internal:11434/api/chat
LLM_MODEL=qwen2.5:7b
OLLAMA_TIMEOUT=400

# Course LLM
LLM_PROVIDER=cyberlab
CYBERLAB_BASE_URL=...
CYBERLAB_API_KEY=...
CYBERLAB_MODEL=...

# Postgres instead of SQLite
DATABASE_URL=postgresql+asyncpg://user:pass@host.docker.internal:5432/jobsearch
```

## Data

- Mount a volume to persist the database, audit log and postings:
  `-v ai_jobsearch_data:/app/data`.
- On first start the baked sample postings are copied into `data/jobs` when it is empty.
  Drop your own `job-*.json` files into the volume to test other postings.
- Data can also change at runtime: upload a CV in the UI, paste a posting with
  `POST /jobs/paste`, or switch `JOB_CONNECTORS`.

## Check it

```bash
curl localhost:8000/health        # {"status":"ok"}
curl localhost:8000/environment   # {"environment":"http://...","model":"qwen2.5:7b"}
curl localhost:8501/_stcore/health  # ok
```

The Streamlit UI runs in the same container and calls the API on `127.0.0.1:8000`
internally, so it needs no extra configuration.

## Pentesting window

Set the window in `.env` (`PENTEST_WINDOW_START` / `PENTEST_WINDOW_END`, ISO 8601, start
inclusive, end exclusive). With neither set, the container always runs. Started outside
the window, the entrypoint deletes the application source and exits; the image itself is
unchanged. An invalid or half-configured window exits without deleting anything.
Recreate the container (`docker rm ai_jobsearch_group9`, then `docker run` again) to
start it inside the window.
