# SupportFlow v2 — Master Plan (source of truth)

_Owner: Sanjay Meghwal · Written 16 Dec 2026 · Timeline: 16 Dec 2026 → 28 Feb 2027 (feature freeze 21 Feb) · Time: 6–8 h/week · Budget: ₹0/month (free tiers only)._

Every human and AI assistant working on this repo follows this file. If code and this plan disagree, stop and ask Sanjay before changing either.

---

## 0. Goal (what "finished" means)

A **public, deployed, honest, explainable** AI support platform that a recruiter can open from a link and try in 60 seconds:

1. A customer creates a ticket → the AI drafts a reply using the company's policies and the customer's real order data → the reply cites its sources.
2. Risky or uncertain cases go to a human review queue; a support agent approves, edits or rejects.
3. Refunds can be *requested* by the AI but only a human can approve them.
4. Every claim in the README is true, backed by code, tests and measured numbers (with sample size).
5. The git history shows steady, real work in small, well-described commits and pull requests.

---

## 1. Product in one page

**Problem.** Support teams answer the same questions every day ("Where is my order?", "Was my payment received?", "Where is my refund?"). They search scattered tools and long policy documents. Plain chatbots make up policies.

**Core rule: never blindly trust the LLM.**
- Business rules, permissions and ticket states live in normal backend code.
- The AI can only call a few safe, permission-checked tools.
- Anything uncertain or risky goes to a human.

**Demo story (the 60-second test).** "Try as Customer (Asha)" → create a ticket "I was charged ₹2,000 but my order was cancelled. Where's my refund?" → AI draft with sources appears / goes to review → "Try as Agent (Ravi)" → review queue → approve → customer sees the reply.

---

## 2. Current state (audit by Claude Code, 16 Dec 2026; corrected the same day after fetching phases 21–22 from GitHub)

**Built (all phases 0–22):** async FastAPI, Pydantic v2, SQLAlchemy 2 async, Alembic, Postgres 16 + pgvector, full-text search, Redis 7, LangGraph pipeline (retrieve → assemble → enough context? → answer or tool call → tool → synthesis → format check → escalation), hybrid search (vector + keyword, RRF) + cross-encoder reranker, permission-checked order/payment tools, three roles (customer/agent/admin), IDOR protection, human review service, offline eval suite, backend tests (count [__], to re-measure), frontend Vitest tests (count [__]), Docker multi-stage, Compose (dev + prod), GitHub Actions (5 jobs), Nginx/TLS config, 11 ADRs in `docs/decisions/`, React 18 + TS + Vite + Tailwind + TanStack Query.
Phase 21: architecture docs (`docs/architecture.md`, `docs/architecture/*.md`, interview walkthrough). Phase 22: `scripts/demo_seed.py`, demo-login buttons, AI Assistant page that calls `/knowledge/ask`, architecture page.
Admin observability endpoints exist at `/api/v1/analytics/observability/{overview,requests,llm,traces}`.

**Gaps (must fix):**
1. **GitHub looks empty:** default branch is `feature/foundation`; `main` and `feature/foundation` hold only the first commit. All phases live on chained feature branches; they form one linear chain (38 commits, no merges) ending at `feature/portfolio-demo` (`01a8268`).
2. **AI not wired into tickets:** creating a ticket doesn't trigger the AI; no code creates an `AIRun`; `create_human_review()` (review_service.py) is never called. Phase 22 already passes the current user into `/knowledge/ask` (so tools/escalation flags can run there) and the AI Assistant page calls it, but nothing is saved and nothing reaches the review queue.
3. **Seeded AI data looks real:** `scripts/demo_seed.py` inserts a hand-made `AIRun` + `HumanReview`, so the demo review queue shows a review the AI never produced. It also inserts users directly (not via the registration API, as `docs/demo-walkthrough.md` claims).
4. **Docs claim code that doesn't exist or is wrong:** `backend/app/rag/guardrails.py` (doesn't exist); `/api/v1/observability/` (wrong path, see above); "Prometheus-compatible" metrics (no Prometheus code); `docs/architecture.md` and ADR-008 name the retired Llama model.
5. **Eval numbers come from a mock LLM** (P@5 0.32, hallucination 20%, n=20, run 28 Sep 2026).
6. **LLM model retired:** Groq's deprecations page lists `llama-3.3-70b-versatile` as shut down on 16 Aug 2026 (Free/Developer tiers); suggested replacement `openai/gpt-oss-120b` (verified 16 Dec 2026).
7. **Not deployed.** Local PyTorch models are too large for free hosting.
8. **Old LangGraph line (0.2)**; escalation threshold mismatch (0.70 hardcoded in review_service.py vs `CONFIDENCE_THRESHOLD=0.75` in config; plan name is `ESCALATION_THRESHOLD`); integration tests not in CI.
9. **Python version:** the local `.venv` is Python 3.10; LangGraph 1.x, langgraph-checkpoint-postgres and fastembed need Python ≥ 3.11. Docker and CI already use 3.12.
10. **CI triggers:** CI runs on push only for `main` and `feature/**`; the v2 branch names (`feat/`, `fix/`, `docs/`, …) only get CI through a PR to `main`.
11. **Code conflicts with locked decisions (fixed by the planned stages):** `backend/entrypoint.sh` runs `alembic upgrade head` on app start (decision 8); JWT lasts 60 min with 7-day refresh tokens and a public `/register` page exists (decision 11); the login page has a public **Admin** demo button (launch checklist says admin password private); money columns are `Numeric(10,2)` (decision 13).
12. **Secrets:** full-history pattern scan on 16 Dec 2026 (all refs, 38 commits) found no real keys, only placeholders and test values; `.env` never committed. A gitleaks run is still to do.

**Open questions for Sanjay:** keep ADRs in `docs/decisions/` or move to `docs/adr/`; remove or hide the public Admin demo button; apply `NUMERIC(12,2)` to new refund tables only or also to existing orders/payments; OK to install gitleaks (free tool).

---

## 3. Target architecture (free-only, verified Dec 2026)

```
Browser (recruiter / visitor)
   │ HTTPS
   ▼
Cloudflare Pages ── React SPA (demo-login buttons, Turnstile on demo login)
   │ HTTPS + Bearer JWT (exact-origin CORS list)
   ▼
Google Cloud Run, asia-south1 (Mumbai) ── ONE FastAPI container, max instances 1
   • LangGraph 1.x pipeline        • fastembed ONNX: bge-small-en-v1.5 (384-d) + MiniLM-L-6 reranker
   • /healthz (no DB) + /readyz    • rate limits + daily LLM budget (Upstash)
   │                 │                    │                       │
Neon Postgres 16   Upstash Redis       Groq free:              Langfuse (traces)
+ pgvector 0.8.x   (limits, quotas)    openai/gpt-oss-120b     Sentry (errors)
(data, vectors,                        → Gemini free fallback  UptimeRobot → /healthz
 checkpoints)                          → cached answers
GitHub Actions: lint → unit + integration tests (pgvector service) → retrieval eval gate → build → deploy (OIDC, no stored keys)
```

- No card for Google Cloud → **Render free** (512 MB, sleeps after 15 min) as host, reranker behind a flag if memory is tight.
- Not used (reasons): Fly.io (no free plan for new users), Railway (not free), Hugging Face Spaces (Docker Spaces need a paid plan), Supabase free (pauses after 7 days idle), Render free Postgres (expires after 30 days).
- Free tiers change: check official pages before relying on a number.

---

## 4. Locked decisions (change only with Sanjay's written OK + an ADR)

1. **LLM:** model ID in env (`LLM_MODEL=openai/gpt-oss-120b`); one `LLMClient` interface; Groq → Gemini fallback on 429/5xx; retries with backoff; 20 s timeout; `mock` provider for tests. No payment method on any LLM account; Gemini key in a Google project with no billing.
2. **Embeddings:** `BAAI/bge-small-en-v1.5`, 384 dimensions (changing = re-embed everything + new column + new eval baseline).
3. **Model runtime:** fastembed (ONNX). Remove torch and sentence-transformers.
4. **Vector index:** HNSW, cosine.
5. **Postgres 16** everywhere (local Docker, CI service container, Neon).
6. **Driver:** psycopg 3 for SQLAlchemy (async) and the LangGraph checkpointer.
7. **All async.** Never call sync DB code inside async endpoints. CPU-bound ONNX calls run in a thread pool.
8. **Neon connections:** app uses the pooled host (`prepare_threshold=None`); Alembic migrations and `checkpointer.setup()` use the direct host. Migrations never run automatically on app start.
9. **LangGraph 1.3.x + langgraph-checkpoint-postgres 3.3.x**, pinned together (latest on 16 Dec 2026: 1.3.3 and 3.3.0; both need Python ≥ 3.11, so Python 3.12 everywhere); keep the custom StateGraph; no `langchain_community`, no `create_react_agent`.
10. **Identity:** user and role come only from the JWT; `thread_id = ticket_id`.
11. **Auth:** 30-min Bearer JWT; demo-login buttons; real sign-up disabled in the public demo; exact-origin CORS; no cookies.
12. **AI draft runs synchronously** via an explicit endpoint (`POST /tickets/{id}/ai-draft`) that the frontend calls right after ticket creation, with a loading state. **Do not** use FastAPI BackgroundTasks or a background worker for it on Cloud Run: with request-based billing, CPU is only given while a request is being handled, so background work after the response can stall.
13. **Refunds:** `refund_requests` with UNIQUE `idempotency_key`; append-only `audit_log`; money as `NUMERIC(12,2)`.
14. **Config:** one pydantic-settings `Settings` class; one source for every threshold (`ESCALATION_THRESHOLD`); app fails fast if a required variable is missing; `.env.example` committed, `.env` never.
15. **Data:** synthetic only — own policy docs, generated orders/payments, Bitext customer-support questions (CDLA-Sharing-1.0) for question styles. No real personal data.

---

## 5. Scope

**In scope for v2:** everything in section 6.
**Out of scope (do not build):** Kubernetes, microservices, Kafka, real user sign-up, public document upload, paid services, custom domain, mobile app, fine-tuning. **Stretch only if ahead of schedule:** SSE streaming, sandboxed per-session upload.

---

## 6. Stage plan (every stage ends with a working public URL)

### Stage 0 — Clean start + risk spike (16–21 Dec)
- 0.1 Ownership confirmed by Sanjay (Path A: v1 is his → continue this repo. Path B: not clearly his → new repo, rebuild from this plan, no copied files).
- 0.2 Secrets scan of the **full git history** (gitleaks or equivalent); rotate any key found; add gitleaks pre-commit hook; check `.gitignore` covers `.env`.
- 0.3 Git cleanup (Path A): create a backup tag first; check the phase branches form one linear chain; **fast-forward** `main` to the last phase branch, `feature/portfolio-demo` (no rebase, no squash, no force-push); push; set `main` as GitHub default branch; tag `v1.0-prototype`; turn on branch protection for `main` (PR + CI required); delete merged branches only after verifying.
- 0.4 Docs truth pass: every claim must match code. Remove or mark "planned (v2, Stage X)": guardrails.py, `/api/v1/observability`; label eval numbers "mock LLM, n=20".
- 0.5 Add `docs/V2_PLAN.md` (this file), `docs/PROGRESS.md`, `docs/failures.md` (F-001 … from section 2), keep ADRs in `docs/adr/`, update `CLAUDE.md`.
- 0.6 Deploy spike on a separate branch `spike/deploy-check` (never merged as-is): fastembed container with both models → host (record memory, cold start, embed+rerank latency); Neon pgvector + HNSW query via pooled host; checkpointer setup (direct) + 2-turn resume after redeploy (pooled); Upstash counter; Groq `gpt-oss-120b` JSON tool call + forced 429 → Gemini; Cloudflare Pages → API call (CORS); GitHub Actions OIDC deploy.
- **Done when:** `main` shows the full history; secrets clean; docs truthful; spike numbers in PROGRESS.md; go/no-go decided on 21 Dec (go = memory < 1.2 GiB, cold start < 15 s, resume works, CORS works; else switch host now).

### Stage 1 — Foundation upgrades (22–28 Dec) · tag `v2.0-stage1`
- 1.0 Python 3.12 local venv (matches Docker and CI).
- 1.1 LLMClient + `gpt-oss-120b` + Gemini fallback + mock provider.
- 1.2 torch → fastembed (same models); parity check on the eval set; ADR.
- 1.3 LangGraph 0.2 → 1.3.x + checkpoint-postgres 3.3.x; remove deprecated APIs; lock file.
- 1.4 psycopg 3; pooled/direct URLs in Settings.
- 1.5 Single Settings; threshold from config only; fail-fast config.
- 1.6 Integration tests back in CI (Postgres 16 + pgvector service container; mock LLM); CI push triggers cover the v2 branch names; migrations removed from `entrypoint.sh` (separate step).
- 1.7 Deploy staging (backend + frontend).
- **Done when:** staging answers a policy question with citations on `gpt-oss-120b`; CI green incl. integration tests; image < 1 GB.

### Stage 2 — Wire the AI into the product + first public release (29 Dec–4 Jan) · tag `v2.0-stage2`
- 2.1 Ticket created → frontend calls `POST /tickets/{id}/ai-draft` → graph runs with current user + ticket → `AIRun` saved (model, prompt version, tokens, latency, sources, confidence) → escalation triggers → `create_human_review()`; else draft goes to the agent for approval.
- 2.2 Agent ticket page: AI draft + sources + tools used + approve/edit/reject; approved reply saved as a ticket message.
- 2.3 `/knowledge/ask` passes the user (agent-only "Ask knowledge" page) or is removed.
- 2.4 Seed + demo: extend the existing `scripts/demo_seed.py` (remove the hand-made `AIRun`/`HumanReview` rows or label them as seeded; synthetic orders, payments, 10–15 policy docs, demo users Asha / Ravi / admin), demo-login buttons, `DEMO_MODE`, public upload disabled, nightly reset.
- 2.5 Limits (Upstash): demo login 10/h per IP; questions 6/min and ~20/day per IP; ~10 AI drafts per demo token; global daily LLM budget → cached read-only mode + friendly message; kill switch `LLM_ENABLED=false`; input ≤ 600 chars, max_tokens ≤ 600, ≤ 3 tool calls.
- 2.6 End-to-end test: ticket → AI draft → review queue (mock LLM); ownership tests.
- 2.7 Prod deploy; README v1 with live link + demo buttons at the top; UptimeRobot.
- **Done when:** a stranger opens the link, creates a ticket as Asha, and the AI draft appears or goes to review; Ravi approves; Asha sees the reply; AI analytics show real numbers.

### Stage 3 — Conversation memory (5–11 Jan) · tag `v2.0-stage3`
- AsyncPostgresSaver, `thread_id = ticket_id`; follow-up messages use history; history trimming; test resume after redeploy.
- **Done when:** a 3-message ticket conversation works on prod after a redeploy.

### Stage 4 — Refund request + human approval (12–18 Jan) · tag `v2.0-stage4`
- `request_refund` tool → eligibility check (policy + order state) → pending refund with idempotency key → `interrupt()` → agent approve/edit/reject → `Command(resume=…)` → `audit_log` row.
- Tests: double-submit = 1 refund; reject path; resume after redeploy.
- **Done when:** Asha requests, Ravi approves, audit log shows both, on prod.

### Stage 5 — Honest evals + real guardrails (19 Jan–1 Feb) · tag `v2.0-stage5`
- 60 retrieval questions labelled by **fact ID** (Recall@5, MRR, nDCG@5), LLM-free, run on every PR as the CI gate (fail if Recall@5 drops > 0.05 below baseline).
- 20 agent tasks + 20 safety tests (prompt injection, data exfiltration, policy override) on the **real** model, split across days for free quota.
- Build the real `guardrails` module the docs described: input length/format checks, injection-pattern checks, citation-required output check.
- Every number in README states model, n, date, and mock vs real.
- **Done when:** README eval table + CI badge; a deliberately broken retriever fails CI.

### Stage 6 — Observability + experiments (2–15 Feb) · tag `v2.0-stage6`
- Langfuse traces (retrieve, rerank, LLM, tools; tokens, latency); admin-only observability endpoint (or removed from docs).
- Experiments: chunk size 300/500/800, reranker on/off, hybrid vs vector vs keyword, `ef_search`; p50/p95 latency; tokens per answer; failure log top 10; light load test of limits.
- **Done when:** experiment table + failure log in `docs/`; OWASP LLM Top 10 checklist ticked.

### Stage 7 — Recruiter-ready launch (16–28 Feb; feature freeze 21 Feb) · tag `v2.0`
- README rewrite: live link + demo logins + 60-second GIF + one architecture diagram at the top; phase-by-phase detail moved to `docs/`.
- 3-minute video; ADR index; failure log; "How I used AI tools" section; licences; limitations.
- Repo public; pinned on GitHub profile; LinkedIn post with real numbers only.

**If behind schedule:** cut stretch goals and Stage 6 experiments first. Never cut deployment, tests, evals or the README.

---

## 7. Git workflow (honest and steady)

- `main` is always deployable and protected (PR + green CI required).
- One branch per task: `feat/…`, `fix/…`, `test/…`, `docs/…`, `chore/…`, `refactor/…`.
- Small commits, one logical change each, with clear messages (`feat: wire ai-draft endpoint to ticket flow`, `fix: read escalation threshold from settings`).
- Push at the end of every work session (work-in-progress stays on its branch).
- One pull request per task with what / why / how tested; merge with a merge commit after CI passes.
- Tag the end of every stage.
- **Never:** force-push `main`, rewrite pushed history, change commit dates, commit secrets, commit model files or large data.
- The real, dated trail of commits, PRs and CI runs over these 10 weeks is the proof of the work. Being open about using AI tools (README section) is expected in 2026; what interviewers check is whether Sanjay understands and can explain every part.

---

## 8. Quality gates

**Every task:** plan first → small diff → tests written and passing → CI green → docs updated if behaviour changed → PROGRESS.md updated.
**Every stage:** staging smoke test passes → prod smoke test passes on the live URL → migrations ran before traffic and are backward compatible → gitleaks clean → free-tier usage checked → stage tag pushed.

---

## 9. Safety and ₹0 cost rules

- Untrusted-document wrapper; least-privilege tools filtered by the JWT user; refunds need human approval; Pydantic-validated tool calls; answers must cite a source or say "I don't know"; LLM output rendered as sanitised text.
- `/docs` hidden in prod; HTTPS only; CORS allowlist; no secrets in prompts or logs.
- Cloud Run max instances 1; budget alert ₹100; no payment methods on LLM/Neon/Upstash accounts.
- Uptime ping hits `/healthz` only (never the DB, to save Neon compute hours).

---

## 10. Top risks

| Risk | Prevention / fallback |
|---|---|
| LLM model retired again | Model ID in env; nightly smoke test; Gemini fallback |
| Free LLM quota hit (429) | Fallback, cache, quota message, demo video |
| Out of memory on host | fastembed only; measured in spike; reranker flag |
| Cold start during interview | Open link 2 min early; video backup |
| Neon compute hours used up | Ping never touches DB |
| "prepared statement does not exist" | `prepare_threshold=None` on pooled; migrations on direct |
| Migration fails on deploy | Separate migration step before traffic; `alembic upgrade` from empty DB in CI |
| CORS errors | `CORS_ORIGINS` env list; smoke test from real frontend |
| Secret leak | gitleaks + push protection; rotate immediately |
| Background AI work stalls on Cloud Run | Synchronous ai-draft endpoint (decision 12) |
| Docs drift from code again | Docs truth check in every stage gate |
| Running out of time | Feature freeze 21 Feb; cut stretch first |

---

## 11. Launch checklist

- [ ] Live URL + demo buttons work; admin password private; nightly reset green 7 days.
- [ ] README: pitch, live link, GIF, video, diagram, how it works, eval table (model, n, date, mock vs real), experiments, failure log, ADRs, safety and limits, "How I used AI tools", local setup, licences, limitations.
- [ ] Every README/docs claim verified against code.
- [ ] Repo public, `main` default, CI + uptime badges green.
- [ ] Resume bullet, LinkedIn post and portfolio card with measured numbers only.
