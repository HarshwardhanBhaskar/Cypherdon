# Cypherdon

Multi-service backend platform for job application tracking, multi-tenant email queuing, ATS resume scoring, and automated job scraping.

## Problem Statement

High-volume job search workflows require coordinating resume-to-job matching, rate-limited outbound email delivery, multi-tenant access control, and background job ingestion across heterogeneous runtimes. Cypherdon separates transactional state management, tenant isolation, and scheduled email dispatch into a Java Spring Boot core while delegating NLP/LLM inference and scraping to dedicated Python services.

## Architecture

```text
┌───────────────────────────┐
│        frontend/          │
│ (Next.js / TypeScript)    │
└─────────────┬─────────────┘
              │ HTTP / WebSocket (VettingWebSocketHandler)
              ▼
┌───────────────────────────┐        SQL / JPA        ┌──────────────────┐
│     spring-backend/       ├────────────────────────►│    PostgreSQL    │
│   (Spring Boot / Java)    │◄────────────────────────┤   (database/)    │
│  - TenantFilter & Auth    │                         └──────────────────┘
│  - EmailWorker & Queue    │
│  - LedgerService          │
└──────┬──────────────┬─────┘
       │              │
       │ Internal API │ HTTP
       ▼              ▼
┌──────────────────┐  ┌───────────────────────────┐
│    backend/      │  │         scraper/          │
│ (FastAPI/Python) │  │    (main_scraper.py)      │
│  - ATS Scorer    │  └───────────────────────────┘
│  - Agent & Bot   │
└──────────────────┘
```

- **`spring-backend/` (Java, Spring Boot):** Core transactional backend handling multi-tenant request filtering (`TenantFilter`, `TenantContext`), internal service authentication (`InternalApiKeyFilter`), ledger accounting (`LedgerService`), scheduled SMTP dispatch (`EmailWorker`, `EmailQueueService`), and WebSocket vetting updates (`VettingWebSocketHandler`).
- **`backend/` (Python, FastAPI):** AI and auxiliary API service (`routers/`, `services/`) providing resume parsing and ATS scoring (`services/resume/`), job matching (`matcher.py`), cold email generation (`email_generator.py`), and a Telegram bot companion (`backend/bot/main.py`).
- **`database/` (PostgreSQL):** Versioned SQL schema and migrations (`schema.sql`, `migration_v2.sql`, `migration_v3.sql`, `migration_v4_b2b.sql`).
- **`scraper/` (Python):** Standalone job ingestion script (`main_scraper.py`).
- **`frontend/` (Next.js, TypeScript):** Web dashboard for application tracking, resume scoring, and campaign management.

## Key Engineering Decisions

- **Decision:** Separate transactional workflows (`spring-backend/` in Java Spring Boot) from LLM/NLP tasks (`backend/` in Python FastAPI) behind `AiProxyController` and `InternalApiKeyFilter`. **Trade-off:** Keeps database transactions, ledger updates, and SMTP scheduling in strongly typed Java while isolating Python LLM dependencies, at the cost of HTTP serialization between services.
- **Decision:** Persist outbound emails in PostgreSQL (`EmailTask` / `EmailTaskRepository`) and process them asynchronously via a scheduled `EmailWorker` instead of sending SMTP requests inline during HTTP calls. **Trade-off:** Prevents slow SMTP handshakes from blocking API responses and enables retryable state transitions (`EmailStatus`), while introducing polling delay between queue insertion and delivery.
- **Decision:** Enforce multi-tenancy at the servlet filter layer (`TenantFilter` + `TenantContext`) and push long-running vetting status over WebSockets (`VettingWebSocketHandler`). **Trade-off:** Centralizes tenant scoping before controller execution and avoids client polling for async vetting tasks, while requiring strict `TenantContext` cleanup per request thread.

## Tech Stack

- **Core Backend:** Java, Spring Boot, JPA/Hibernate, WebSockets
- **AI / Scraper Services:** Python, FastAPI
- **Frontend:** Next.js, TypeScript
- **Database:** PostgreSQL (`database/schema.sql` and migrations)

## Setup and Local Execution

1. Clone the repository:

```bash
git clone https://github.com/HarshwardhanBhaskar/Cypherdon.git
cd Cypherdon
```

2. Apply PostgreSQL schema and migrations from `database/` (`schema.sql`, then `migration_v2.sql` through `migration_v4_b2b.sql`).

3. Configure `.env` / `.env.example` in `spring-backend/`, `backend/`, and `.env.local` in `frontend/`.

4. Start each service in separate terminals:

```bash
# Terminal 1: spring-backend/
cd spring-backend
./mvnw spring-boot:run

# Terminal 2: backend/
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000

# Terminal 3: frontend/
cd frontend
npm install
npm run dev
```

## Testing

- **Spring Boot (`spring-backend/`):** Includes `DemoApplicationTests.java` and `LedgerConcurrencyTest.java`:
  ```bash
  cd spring-backend && ./mvnw test
  ```
- **FastAPI (`backend/`):** Includes `tests/test_agent.py` and `tests/test_profile.py`:
  ```bash
  cd backend && pytest
  ```

## Known Limitations

- **No root container orchestration:** Services (`spring-backend/`, `backend/`, `frontend/`, `scraper/`) must be started individually; there is no root `docker-compose.yml`.
- **Committed runtime artifacts in local tree:** Log files (`*.log`) and local env/build artifacts should be excluded cleanly via `.gitignore`.
- **Limited cross-service E2E coverage:** Unit/concurrency tests exist inside `spring-backend/` and `backend/`, but automated end-to-end tests across all three tiers are not yet implemented.

## Future Work

- Add a root `docker-compose.yml` to orchestrate PostgreSQL, `spring-backend/`, `backend/`, and `frontend/` with one command.
- Replace polling in `EmailWorker` with an event-driven queue or `SKIP LOCKED` batch claim query.
- Add automated CI workflows running `./mvnw test`, `pytest`, and `npm run build` on pull requests.
