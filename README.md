# qgjob: AppWright Job Orchestrator

This project is a distributed job submission and execution pipeline for running Playwright-based mobile automation tests on AppWright.

---

## 🚀 Features

- Dockerized microservices: PostgreSQL, Redis, Job Server (FastAPI), and Job Worker
- Alembic-managed PostgreSQL database schema
- CLI tool to submit test jobs
- Redis queue for prioritizing and distributing jobs
- GitHub Actions CI/CD pipeline for automated validation

---

## 🧱 Architecture

```
                 +------------------+
                 |  GitHub Actions  |
                 +--------+---------+
                          |
                   docker-compose up
                          |
        +---------+-------+--------+--------+
        |         |                |        |
+---------------+    +----------+    +-------------+
|  job-server   |    | postgres |    |    redis    |
| (FastAPI App) |<-->|   DB     |    |   Queue     |
+------+--------+    +----------+    +-------------+
       |
       | REST API / CLI Submit
       v
+------------------+
|   job-worker     |
| (Executes Tests) |
+------------------+
```

---

## ⚙️ Setup Instructions (Docker)

### 1. Clone the repo

```bash
git clone https://github.com/your-org/qgjob.git
cd qgjob
```

### 2. Create a `.env` file from the example

```bash
cp .env.example .env
```

Then update the values or inject them from GitHub Secrets during CI.

### 3. Start the full stack

```bash
docker-compose up --build -d
```

This spins up:
- PostgreSQL
- Redis
- Job server (`backend/main.py`)
- Worker (`backend/job_worker.py`)

### 4. (Optional) Run Alembic migrations manually

```bash
docker-compose exec job-server alembic upgrade head
```

---

## 📦 CLI Usage

You can submit jobs directly using the CLI:

```bash
docker-compose exec job-server python -m backend.cli submit \
  --org-id test-org \
  --app-version-id test-v1 \
  --test-path backend/tests/test_script.js \
  --target dummy
```

---

## 🤖 How Grouping / Scheduling Works

- Jobs are submitted with a **target type** (`dummy` or `device`)
- Jobs are enqueued into **Redis lists**: one list per target (e.g. `queue:dummy`)
- Worker uses blocking pop (`BLPOP`) to wait for a job in its configured queue
- Each job has a priority (optional)
- If a job fails, it can be retried up to `MAX_RETRIES` (from `.env`)

---

## ✅ How to Run an End-to-End Test Submission

```bash
# 1. Submit test job using CLI
docker-compose exec job-server python -m backend.cli submit \
  --org-id test-org \
  --app-version-id test-v1 \
  --test-path backend/tests/test_script.js \
  --target dummy

# 2. Start worker
docker-compose exec job-worker python backend/job_worker.py

# 3. View job status in Postgres
docker-compose exec postgres psql -U $POSTGRES_USER -d $POSTGRES_DB -c "SELECT * FROM jobs ORDER BY created_at DESC LIMIT 5;"
```

---

## 🧪 Run All Tests in CI

GitHub Actions workflow will:

- Start the full stack
- Dynamically discover `*.js` test files
- Submit one job per file
- Process each job using the worker
- Validate that all jobs completed with `status IN ('success', 'failed')`

---

## 📁 Project Structure

```
.
├── backend/
│   ├── main.py             # FastAPI server
│   ├── job_worker.py       # Redis queue processor
│   ├── cli/                # Job submission CLI
│   ├── models/             # SQLAlchemy models
│   ├── db.py               # DB engine + session
│   └── config.py           # Reads env vars
├── alembic/                # DB migration scripts
├── docker-compose.yml
├── .env.example
└── .github/workflows/ci.yml
```

---

## 🧠 Notes

- You must have `playwright` + `appwright.config.ts` in place for test execution
- Worker logs output from the AppWright test runner
- Jobs are marked `success`, `failed`, or requeued on error

---
