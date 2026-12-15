# SupportFlow v2 — Progress

_Updated at the end of every work session. Newest session at the bottom._

## Current status
- **Stage:** 0 — Clean start + risk spike (16–21 Dec 2026)
- **Path:** [A: continue this repo / B: new repo] — pending ownership check
- **Live URLs:** frontend [none yet] · API [none yet] · status [none yet]
- **Host decision:** [Cloud Run / Render] — pending

## Stage tracker
| Stage | Name | Dates | Status | Tag |
|---|---|---|---|---|
| 0 | Clean start + risk spike | 16–21 Dec | in progress | v1.0-prototype |
| 1 | Foundation upgrades | 22–28 Dec | not started | v2.0-stage1 |
| 2 | AI wired into product + first release | 29 Dec–4 Jan | not started | v2.0-stage2 |
| 3 | Conversation memory | 5–11 Jan | not started | v2.0-stage3 |
| 4 | Refund + human approval | 12–18 Jan | not started | v2.0-stage4 |
| 5 | Honest evals + real guardrails | 19 Jan–1 Feb | not started | v2.0-stage5 |
| 6 | Observability + experiments | 2–15 Feb | not started | v2.0-stage6 |
| 7 | Recruiter-ready launch | 16–28 Feb | not started | v2.0 |

## Stage 0 checklist
- [ ] 0.1 Ownership confirmed → Path [A/B]
- [ ] 0.2 Full-history secrets scan; keys rotated: [none / list]; gitleaks pre-commit added — 16 Dec: custom pattern scan of all refs (38 commits) found no real keys; gitleaks run + hook pending approval
- [ ] 0.3 Backup tag created; `main` fast-forwarded to last phase branch; `main` default on GitHub; tag `v1.0-prototype`; branch protection on
- [ ] 0.4 Docs truth pass (guardrails.py, observability endpoint, eval numbers labelled mock)
- [ ] 0.5 V2_PLAN.md, PROGRESS.md, failures.md, CLAUDE.md committed
- [ ] 0.6 Spike: memory [__] MiB · cold start [__] s · embed+rerank p50 [__] ms · pgvector version [__] · checkpointer resume [ok/fail] · Upstash [ok/fail] · Groq JSON + Gemini fallback [ok/fail] · CORS [ok/fail] · OIDC deploy [ok/fail]
- [ ] Go/no-go (21 Dec): [go / switch to ___]

## Decisions (ADRs added in v2)
| ID | Date | Decision | Why | Trade-off |
|---|---|---|---|---|
| ADR-012 | 16 Dec 2026 | Free-only hosting (Cloud Run/Render + Neon + Upstash + Cloudflare Pages + Groq free + Gemini free) | ₹0 budget, real public URL | Daily AI limit, cold starts |
| ADR-013 | 16 Dec 2026 | fastembed (ONNX) instead of torch, same models | Fits free-tier memory, small image | Small score differences; parity check |
| ADR-014 | 16 Dec 2026 | LangGraph 1.3.x + checkpoint-postgres 3.3.x in Stage 1 (pins updated from 1.2.x/3.2.x on 16 Dec after checking PyPI) | Old line out of support; avoid double work | Upfront effort; needs Python ≥ 3.11 |
| ADR-015 | 16 Dec 2026 | Synchronous ai-draft endpoint, no background tasks | Cloud Run gives CPU only during requests | User waits a few seconds (loading state) |

## Failures (interview stories) — details in docs/failures.md
| ID | Symptom | Root cause | Fix | Result (with n) |
|---|---|---|---|---|
| F-001 | Review queue always empty; AI analytics zero | AI never wired into ticket flow; create_human_review never called; no AIRun created | Stage 2 | [__] |
| F-002 | Tools/escalation never ran via /knowledge/ask | User/ticket not passed into graph | User passed since v1 Phase 22; ticket link + saving AIRun/review in Stage 2 | [__] |
| F-003 | Docs claimed guardrails.py, wrong observability path, Prometheus, "registration API" seeding | Docs written ahead of / apart from code | Stage 0 truth pass; guardrails in Stage 5 | — |
| F-005 | First v2 audit was based on a stale local copy (Phase 20) | Phases 21–22 were on GitHub but never fetched to this machine | Always `git fetch` before auditing | — |
| F-004 | LLM calls fail | Groq retired llama-3.3-70b-versatile (16 Aug 2026) | Stage 1: env model ID + fallback | [__] |

## Numbers measured (never invent; model, n, date, mock vs real)
| Metric | Value | n | Model | Date | Mock/Real |
|---|---|---|---|---|---|

## Session log
(append: date · what was done · branch/PR · tests/CI · next task)
