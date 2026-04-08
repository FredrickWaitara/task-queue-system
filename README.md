# Task Queue System (FastAPI + Redis + Worker)

A small, production-inspired **job queue / task processing system** demonstrating:

- **API** to submit jobs and query status/results
- **Redis-backed queue**
- **Worker** that consumes and processes jobs
- **Status tracking**: `PENDING` → `RUNNING` → `SUCCESS` / `FAILED`
- **Docker Compose** for local development

## Architecture
- **API service (FastAPI)**
  - Accepts job submissions
  - Persists a job record to Redis
  - Enqueues the job ID into a Redis queue
  - Exposes status/result endpoints
- **Redis**
  - Queue storage (e.g., Redis List)
  - Job record storage (hash/JSON)
- **Worker**
  - Blocks on the queue (e.g., `BLPOP`)
  - Executes a handler by `job_type`
  - Updates job state and stores result/error

## API (planned)
- `POST /jobs` → submit a job
- `GET /jobs/{job_id}` → fetch job status/result
- `GET /jobs` → list jobs (filter by status)
- `GET /health` → health check

## Local development (Docker)
Once code is implemented, you’ll run:

```bash
docker compose up --build
```

Then verify:

```bash
curl -s http://localhost:8000/health
```

## Example job submission (planned)
Submit a job:

```bash
curl -s -X POST http://localhost:8000/jobs \
  -H 'Content-Type: application/json' \
  -d '{"job_type":"sum_numbers","payload":{"a":2,"b":3}}'
```

Check status:

```bash
curl -s http://localhost:8000/jobs/<job_id>
```

## Sprint document
See `JOB_QUEUE_SPRINT_DOCUMENT.md` for scope, data model, and the 5-day sprint plan.

