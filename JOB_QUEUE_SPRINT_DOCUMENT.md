# Job Queue / Task Processing System

## Project Overview
Build a small but realistic backend that demonstrates how production job queues work.

You will deliver:
- A **FastAPI** service to submit jobs and query status/results
- A **Redis-backed queue**
- A **worker process** that consumes queued jobs and executes them
- **Status tracking** (PENDING, RUNNING, SUCCESS, FAILED)
- **Docker** setup to run Redis + API + worker locally

## Tech Stack
- Backend API: **FastAPI**
- Queue/Store: **Redis**
- Worker: Python process consuming jobs from Redis
- Containerization: **Docker Compose**

## In Scope
1. Job submission via HTTP
2. Queueing and consumption of jobs
3. Job status transitions and persistence
4. Worker execution of at least 1–2 sample job types
5. Docker configuration for local development
6. Minimal tests (optional but recommended)

## Out of Scope (for the sprint)
- Complex scheduling (cron-like triggers)
- Distributed tracing/advanced monitoring stacks
- Advanced auth/roles (unless needed later)
- Horizontal autoscaling strategies beyond “run more workers”

## Proposed Architecture (High Level)
### Components
- **API Service**
  - Validates job request
  - Creates a job record in Redis
  - Enqueues the job identifier into a Redis queue
  - Exposes endpoints for job status and retrieval of results/errors
- **Redis**
  - Stores job records (hashes or JSON strings)
  - Stores queue of job IDs (e.g., Redis Lists)
- **Worker Service**
  - Blocks waiting for queued job IDs
  - Moves job status to RUNNING
  - Executes job handler by `job_type`
  - Stores result or error and updates status

## Data Model (Conceptual)
Each job has:
- `job_id` (unique string/uuid)
- `job_type` (string)
- `payload` (JSON blob)
- `status`:
  - `PENDING` (accepted but not started)
  - `RUNNING` (being processed)
  - `SUCCESS` (completed)
  - `FAILED` (error occurred)
- `created_at`, `updated_at`
- `started_at`, `finished_at` (optional but recommended)
- `result` (JSON blob, on success)
- `error` (string or structured object, on failure)

## API Contract (Draft)
1. `POST /jobs`
   - Request body: `{ "job_type": "...", "payload": { ... } }`
   - Response: `{ "job_id": "..." }`
2. `GET /jobs/{job_id}`
   - Response: job status and (if available) result/error
3. `GET /jobs`
   - Optional query params: `status`, `limit`, `offset`
   - Response: list of jobs (or metadata) for basic browsing
4. `GET /health`
   - Liveness check for API

## Docker Targets
- `redis`: official Redis image
- `api`: FastAPI app container (Uvicorn)
- `worker`: Python worker container (consumes queue and runs handlers)

## Worker Behavior
1. Worker blocks until a job ID is available in the Redis queue.
2. Worker updates job record:
   - status -> `RUNNING`
   - started timestamp
3. Worker executes handler for the job’s `job_type`.
4. Worker updates job record:
   - status -> `SUCCESS` and stores `result`, or
   - status -> `FAILED` and stores `error`
5. Worker continues to next job.

## Sample Job Types (Minimum)
Choose simple handlers to demonstrate end-to-end flow:
- `sum_numbers`: takes `{ "a": number, "b": number }` -> returns `{ "sum": number }`
- `fake_email_send`: takes `{ "to": string, "subject": string }` -> returns `{ "sent": true }`
  - Add a short sleep/delay to visualize asynchronous processing.

## Sprint Plan (5 Days)
### Day 1 — Setup & Skeleton
Deliverables:
- Project folder and initial FastAPI app
- Endpoints:
  - `GET /health`
- Docker Compose with:
  - Redis + API services
- Basic configuration via environment variables (Redis URL, queue name)

Acceptance criteria:
- `docker compose up` runs successfully
- `GET /health` returns OK

### Day 2 — Job Submission & Storage
Deliverables:
- `POST /jobs`:
  - creates job record in Redis
  - enqueues job ID in Redis queue
- `GET /jobs/{job_id}`:
  - returns status and (if available) result/error

Acceptance criteria:
- Submitting a job returns `job_id`
- Immediately after submission, job status is `PENDING`

### Day 3 — Worker Implementation
Deliverables:
- Worker container and worker loop:
  - consumes job IDs from Redis queue
  - updates status to RUNNING/SUCCESS/FAILED
  - executes job handlers by `job_type`
- Implement at least 1–2 sample job handlers

Acceptance criteria:
- Jobs move from `PENDING` -> `RUNNING` -> `SUCCESS` (or `FAILED`)
- API reflects worker outcomes via `GET /jobs/{job_id}`

### Day 4 — Status Browsing & Reliability Basics
Deliverables:
- `GET /jobs` with optional `status` filter
- Improved status fields:
  - timestamps and basic execution duration (optional)
- Basic error handling:
  - invalid job types
  - handler exceptions -> FAILED with stored error

Acceptance criteria:
- You can query job history by status
- Failures appear as `FAILED` with meaningful error info

### Day 5 — Hardening, Docs, (Optional) Tests
Deliverables:
- README with:
  - architecture summary
  - local run instructions (docker compose)
  - example `curl` requests for job submission and checking status
- Add minimal tests if the project setup supports it:
  - API request validation
  - status transitions (can be light integration tests)
- Ensure code is clean and configurable via environment variables

Acceptance criteria:
- Another developer can run the system locally and test the example jobs

## Risks / Notes
- Redis queue semantics depend on the chosen data structures (List vs Streams).
- If you later support retries, you’ll need a clear requeue policy and idempotency strategy.

## How Success Will Be Judged
The sprint is “done” when:
- You can submit jobs via API
- Workers process jobs reliably
- Job status updates are observable via API
- Docker runs API + worker + Redis with minimal manual steps

