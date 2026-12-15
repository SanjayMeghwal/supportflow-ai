# CLAUDE.md — rules for AI assistants in this repo

## Read first, every session
1. `docs/V2_PLAN.md` — the master plan and locked decisions (source of truth).
2. `docs/PROGRESS.md` — what is done and what is next.
Then tell me in 3 lines: current stage, last task done, next task. Wait for my OK.

## About me
Sanjay, ~1 year experience. I must understand and explain every line of this project in interviews. Explain in simple English with short sentences and a real-life example when it helps. I cannot afford mistakes that cause problems later.

## How to work
- One task at a time, from the current stage in `docs/V2_PLAN.md`.
- Plan first: show me the plan (files to change, approach, risks) and wait for my OK.
- Keep each change small (about 200 lines or less). Write or update tests. Run them and show me the output.
- Show me the diff before committing. Commit only after I say OK.
- Use a branch per task (`feat/…`, `fix/…`, `test/…`, `docs/…`, `chore/…`), small commits with clear messages, push at the end of every session, one PR per task.
- After each task: explain what changed and why in simple words, then give me 3 likely interview questions about it with short answers.
- At the end of every session, update `docs/PROGRESS.md` (done, next, decisions, failures, numbers with n).

## Never (ask me first if you think it is needed)
- Force-push, rebase or rewrite pushed history, change commit dates, or delete branches.
- Run migrations against production or Neon `main`.
- Change a locked decision in `docs/V2_PLAN.md` section 4 (if you think one is wrong, explain why and the cost of changing it).
- Add a paid service, paid plan or new dependency without asking. Budget is ₹0.
- Commit secrets, `.env`, model files or large data. Only `.env.example`.
- Write docs or README claims that the code does not support. Never invent numbers; use [__] until measured.
- Use `langchain_community`, `create_react_agent`, torch or sentence-transformers.
- Use FastAPI BackgroundTasks for the AI draft (see decision 12).

## Always
- Check current library versions and free-tier limits against official docs before depending on them; tell me if something may be outdated.
- Keep `main` deployable. CI must be green before merge.
- Separate built, in progress and planned in every summary.
