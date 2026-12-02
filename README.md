# Smart ATS

**An intelligent Applicant Tracking System — version 3.0.0**

Smart ATS turns a traditional ATS from a passive resume database into an active hiring hub: it crawls job boards itself, strips resumes down to verifiable truth, scores candidates on evidence rather than keywords, and moves them through a strict, rule-based hiring pipeline.

> Distilled from the project's 25-chapter architecture document (v3.0.0, Persian original). This README is a working summary for the repo root — the full document remains the authoritative design record.

## The problem

Traditional ATS platforms have two structural failures, identified in the discovery phase:

1. **Systemic isolation** — they only see jobs registered inside themselves, cut off from the real job market on LinkedIn, Google, Jobinja and Quera.
2. **Fraudulent data crisis** — they match on string/keyword matching, so keyword-stuffed resumes pass simple filters while real expertise is missed.

The result: wasted interview time with candidates whose claimed skills don't hold up, and a higher cost-per-hire.

Smart ATS answers with a paradigm shift: from *data management* to *data validation*.

## What it does

- **Autonomous job aggregation** — crawls LinkedIn, Google, Jobinja and Quera with headless Playwright workers (Celery), normalises heterogeneous listings into one standard JSON schema.
- **Truth-stripping verification** — resumes are parsed locally with Ollama + Qwen-Coder, then every claim is checked against public evidence before a candidate reaches a human.
- **Semantic matching** — skills are embedded as 768-dimensional vectors in Qdrant and matched with cosine similarity, so "developed servers" and "backend developer" are recognised as the same thing.
- **Deterministic hiring pipeline** — a strict state machine governs every status change; no candidate can skip verification.
- **Real-time Kanban** — employers drag candidates between columns; state syncs over WebSocket with a Zustand store.

## Architecture

From monolith to asynchronous service-oriented architecture (Async SOA):

| Layer | Technology |
|---|---|
| API core | FastAPI (ASGI, `asyncio` event loop) |
| Frontend | Next.js 14, App Router, Atomic Design |
| Primary database | PostgreSQL (ACID, Row Level Security) |
| Vector database | Qdrant (HNSW, cosine distance, 768-dim) |
| Queue / broker | Celery + Redis |
| Crawler | Playwright (headless Chromium) |
| Local AI | Ollama + Qwen-Coder |
| Cache / rate limiting | Redis (token bucket) |
| Observability | ELK stack, Prometheus + Grafana |
| Auth | Stateless JWT, Bcrypt / Argon2, RBAC |

Services are decoupled and communicate through a message broker, so long-running work (crawling, AI extraction, verification) never blocks the API.

## Data model (PostgreSQL)

Core tables: `companies`, `jobs`, `candidates`, `applications`.

Enums:

```sql
CREATE TYPE job_source_enum AS ENUM
  ('INTERNAL', 'LINKEDIN', 'GOOGLE', 'JOBINJA', 'QUERA');

CREATE TYPE application_status_enum AS ENUM
  ('REGISTERED', 'PENDING_VERIFICATION', 'SCREENING',
   'TECH_INTERVIEW', 'HR_INTERVIEW', 'OFFER_EXTENDED',
   'HIRED', 'REJECTED', 'FLAGGED_REJECTED');
```

Key integrity rules:

- `applications` has `UNIQUE(job_id, candidate_id)` — one application per candidate per job.
- `ON DELETE CASCADE` from companies to jobs, and from jobs/candidates to applications.
- `integrity_flag` (default `TRUE`) — set to `FALSE` by the verification layer when a claim fails; the resume is then hidden from employers immediately.
- Indexes: B-Tree on `jobs(source_type)`, partial index on `applications(integrity_flag) WHERE integrity_flag = FALSE`, GIN index on `jobs.skills_required`.
- Concurrency: optimistic locking (PostgreSQL MVCC) plus `SELECT ... FOR UPDATE` / `SERIALIZABLE` transactions on sensitive state changes, to prevent race conditions on the Kanban board.

## The state machine

Every transition is validated against an explicit matrix — an invalid move returns `400 Bad Request`, and moving to `SCREENING` with a failed integrity flag returns `403 Forbidden`.

| From | Allowed next states |
|---|---|
| `REGISTERED` | `PENDING_VERIFICATION` |
| `PENDING_VERIFICATION` | `SCREENING`, `FLAGGED_REJECTED` |
| `SCREENING` | `TECH_INTERVIEW`, `REJECTED` |
| `TECH_INTERVIEW` | `HR_INTERVIEW`, `REJECTED` |
| `HR_INTERVIEW` | `OFFER_EXTENDED`, `REJECTED` |
| `OFFER_EXTENDED` | `HIRED`, `REJECTED` |
| `HIRED`, `REJECTED`, `FLAGGED_REJECTED` | — (terminal) |

`PENDING_VERIFICATION` is the key innovation: after registration, a candidate is held here while async Celery workers verify their GitHub and LinkedIn history. Only a verified candidate reaches `SCREENING`; a failed one goes straight to `FLAGGED_REJECTED`.

## Verification engine

### 1. Resume extraction (local AI)

PDF text is extracted with `pdfplumber` and sent to Qwen-Coder on a local Ollama instance (`http://localhost:11434/api/generate`, model `qwen_coder_v2`). The model must return strict JSON matching a Pydantic schema (`ExtractedResumeSchema`: skills, GitHub username, LinkedIn URL, years of experience) — no markdown, no prose. Keeping the model local means candidate PII never leaves the organisation's infrastructure and there are no token costs.

### 2. GitHub integrity check (0–100)

Celery workers scan the candidate's public repositories and score them:

- Up to **60 points** for repositories matching claimed skills
- **+25** if dependency files (`requirements.txt` / `pyproject.toml`) are present
- Up to **+15** for stars received

Below **50**, `integrity_flag` is set to `FALSE` and the application moves to `FLAGGED_REJECTED`.

### 3. LinkedIn cross-matching

Company names (NER) and employment timelines from the resume are compared with the candidate's public LinkedIn profile. A difference of up to **3 months** is tolerated as a reporting margin; larger gaps, or a company missing from LinkedIn, set `linkedin_match_status` to `MISMATCH_DETECTED`.

### 4. Semantic matching

Job descriptions and candidate skills are embedded and stored in a Qdrant collection (`smart_ats_skills_embeddings`, cosine distance). Matching uses cosine similarity:

```
similarity(A, B) = (A · B) / (‖A‖ · ‖B‖)
```

Top matches are returned with a default threshold of **0.70**.

## API (FastAPI, `/api/v1`)

| Endpoint | Description |
|---|---|
| `GET /jobs?source_type=&page=&limit=` | List crawled jobs, with source filter and pagination |
| `POST /applications` | Submit a resume (PDF) with GitHub username and LinkedIn URL; triggers async verification |
| `GET /applications/verification/{id}` | Integrity score and flag for HR / Tech Lead review |

All endpoints require a role-checked JWT. Global exception handling maps internal errors to standard HTTP codes (400, 401, 403, 429).

## Crawling

- Celery Beat schedules periodic crawls; Redis is the broker.
- Playwright runs headless Chromium (`--no-sandbox`, `--disable-dev-shm-usage`) and waits for `networkidle`.
- Anti-bot layer: rotating residential/datacentre proxies, random delays, and stealth headers / fingerprint spoofing to get past Cloudflare WAF challenges.
- Crawled HTML is cleaned and normalised by `JobNormalizerService` into `NormalizedJobSchema` (title, company, description, lower-cased skills, original URL), validated with Pydantic, then stored in `jobs` with its `source_type`.

## Frontend

- **Next.js 14 + App Router**: SSR for public job pages, CSR for the employer Kanban dashboard.
- **Atomic Design**: atoms (`Button`, `Input`, `SkillBadge`, `ResumeUpload`), molecules (`SearchBar`, `CandidateCard`), organisms (`KanbanBoard`, `StatusColumn`).
- **State**: Zustand store (`useKanbanStore`) — `fetchCandidates`, `moveCandidate`, `updateCandidateStateInStore`. Drag-and-drop triggers a `PATCH` to the API; on success the new state is broadcast over WebSocket to every open board.
- **Visual identity**: glassmorphism + hacker-aesthetic — translucent cards, backdrop blur, neon-green accents, flagged columns in dashed red.

## Security

Roles (enforced with FastAPI dependency injection, `RoleChecker`):

| Role | Access |
|---|---|
| Admin | Full access, dashboards, company and role management |
| HR Manager | Create jobs, view applicants, move status up to the HR interview |
| Tech Lead | Read-only on candidates in `TECH_INTERVIEW`, submits technical assessment |
| Candidate | Own profile and own applications only |

- Stateless JWT (no server-side sessions), passwords hashed with Bcrypt/Argon2, never stored in plain text.
- Multi-tenancy via PostgreSQL Row Level Security: every query is filtered by `company_id` at the ORM/database level.
- Rate limiting: Redis token bucket, e.g. 3 resume uploads per minute per IP — over the limit returns `429 Too Many Requests`.

## Testing & quality

- TDD: unit tests for the state machine (with mocking), integration tests for the full application flow, load tests with Locust (`ATSTrafficSimulatorUser` — browsing jobs and submitting resumes, thousands of concurrent requests).
- Observability: centralised JSON logs to Logstash (ELK), Prometheus + Grafana metrics (CPU/RAM, Celery queue alerts), cAdvisor.
- Disaster recovery: incremental backups every 6 hours, full backup every 24 hours, failover target under 1 hour.

## Production KPIs (target)

- **False Interview Reduction Rate**: −40% failed interviews
- **Crawler Success Rate**: > 85% (vs. requests blocked by WAFs)
- **Hire-to-Time**: time from `PENDING_VERIFICATION` to `HIRED`

Deployment target noted in the design document: `Kadcoda.ir`.

## Known limitations — stated honestly in the design document

1. **Brittle crawling**: extraction depends on the target sites' DOM/CSS. A layout change on LinkedIn or Google can break a parser until it is updated.
2. **Legal / ToS risk**: systematic scraping may conflict with platforms' Terms of Service; sustained crawling risks IP blacklisting or cease-and-desist notices.
3. **False negatives (bias)**: treating "no public GitHub repos" as a negative signal is biased — many senior/staff engineers work under NDA in private repositories. The scoring must not silently discard them; this is the document's own flagged risk and the most important thing to fix next.

## Project status

- Version **3.0.0** (release branch, final version per the design document)
- Repository: `Parham20121391/Smart-ATS`
- Last active development: November 2026 (release v3.0.0 — production CI/CD, commercial KPI tracking, crawler success dashboard; plus observability, backup/failover and multi-tenant RLS work)
- Author / architect: Parham Rahimpour
