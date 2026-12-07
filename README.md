# Crash-safe Job Queue

A job queue built with **FastAPI** and **PostgreSQL**. Workers can be killed at any moment (`kill -9`), and no job is lost or done twice.

🇷🇺 [Читать на русском](README.ru.md)

## Result

I killed workers on purpose while 30,000 jobs were running:

| What I tested | Result |
|---|---|
| Jobs processed (3 runs × 10,000, 8 workers) | 30,000 |
| Workers killed with `kill -9` | 293 |
| Lost jobs | **0** |
| Duplicate side effects | **0** |
| Duplicate `POST` requests sent at the same time (run 1) | 1,294, all recognised, no second job created |

Raw logs: [`docs/chaos/`](docs/chaos/)

**Status:** correct under crashes, but not production-ready yet. There is no connection pool and no load test (see [What is missing](#what-is-missing)).

## How it works

```mermaid
flowchart LR
    C[Client] -->|HTTP| A[API<br/>FastAPI]
    A --> D[(PostgreSQL)]
    W[Workers] -->|claim and finish jobs| D
```

Clients create jobs through the API. Workers take jobs from the database, run them and save the result. Six problems come up, and each has one fix:

| Problem | Fix |
|---|---|
| Two workers take the same job | One SQL statement with `FOR UPDATE SKIP LOCKED`. The database lets only one worker lock a row, the others skip to the next job. |
| A worker dies in the middle of a job | A job is taken for a 10-second **lease**. A live worker renews it every ~3 seconds (heartbeat). If the worker dies, the lease runs out and another worker takes the job. |
| A frozen worker wakes up late and writes an old result | Every claim increases `attempt`. A job can be finished only if `attempt` still matches (**fencing token**). The old worker's update changes 0 rows and its result is dropped. |
| A job crashes every worker that touches it | At most 5 attempts, then the job is marked `failed`. |
| A client sends the same `POST` twice | `idempotency_key` is unique. The second request returns the existing job (`200` instead of `201`). |
| A client cancels while the job is finishing | Both updates check `state = 'running'` and the row lock puts them in order. One wins, the other gets `409`. |

**Guarantee:** a job may be *run* more than once (after a crash), but its result is *saved* at most once. This covers results stored in the database. An external effect such as an email would need its own idempotency key.

## Run it

```bash
git clone https://github.com/yazmyrad/training-job-queue.git
cd training-job-queue
docker compose up --build
```

This starts PostgreSQL, the API on port 8000 and 8 workers.

```bash
curl localhost:8000/health
# {"status":"ok","db":"ok"}

curl -X POST localhost:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key": "order-1", "payload": {"x": 1}}'
```

## API

| Method | Path | Result |
|---|---|---|
| `POST` | `/jobs` | `201` new job, `200` job with this key already exists |
| `GET` | `/jobs/{id}` | `200` job, `404` not found, `422` bad id |
| `POST` | `/jobs/{id}/cancel` | `200` cancelled, `409` already finished, `404` not found |
| `GET` | `/health` | API and database status |

Job states: `queued` → `running` → `succeeded` / `failed` / `cancelled`

## What is missing

These are my next steps:

- **No connection pool.** Every request opens a new database connection.
- **No load test.** I never measured the queue at 100 requests per second.
- **No `/metrics` endpoint** for queue depth and error counts.
- **Long jobs ignore a graceful stop.** `SIGTERM` is only checked between jobs.
- **One machine only.** No tests for clock differences, network failures or a database restart.

## More

- [`DESIGN.md`](DESIGN.md): one-page design note
- [`docs/DETAILS.md`](docs/DETAILS.md): full test evidence, what surprised me, and how I used AI tools

I used AI assistants for design discussion, code review and drafting test scripts. The design decisions are mine.
