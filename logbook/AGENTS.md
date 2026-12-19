# AGENTS.md — logbook workspace

This folder is a logbook: plain-text notes a human and AI agents share across
sessions. This file is the entry point; the full guide is `SYNC.md`.

## 1. Sync with the project (every new session)
1. Read `ai/prompt.md` and `index.md` to learn what the project is and its main
   areas. (If `ai/prompt.md` is still the empty template, read `SYNC.md`,
   `resources/`, and the initial task in `tasks/` to seed `ai/prompt.md` and `index.md`.)
2. Reply with a brief `synced:` check-in (2–3 lines in your own words: what this
   project is and its main areas/repos), so the human sees you are oriented.
3. If a task was given, go straight into step 2 below; otherwise wait for direction.

## 2. Work a task
- Read that task's `index.md`, notes, and `context/` (or `Active focus` in `index.md`
  if asked to continue). Consult `ai/diary.md` only when resuming prior work on that
  task or checking past decisions/dead-ends — skip it on a brand-new task.

## Where you may write
- `ai/**`, `index.md`, `tasks/*/playground/**`: yours. Edit freely, don't ask.
  In `index.md`, keep every line the human adds.
- Everything else in `tasks/*/` (notes, `index.md`, `context/`): the human's.
  Read only, unless explicitly requested.
- `resources/`: shared durable ground truth. Add files, never rewrite them.
- Tasks marked DONE or WONTDO in `index.md` are archive: read, don't edit.
- `confidential/`: read when needed; never copy its values out (`<see confidential/FILE>`).
- `restricted/`: never open, list or search.

## Memory & handoff
- Keep knowledge in these files only — never in IDE/harness-local memory stores.
- Before handing back, update: (1) `ai/diary.md` (outcome + dead-ends, status
  `TODO | ONGOING | BLOCKED | DONE | WONTDO`, what verified `DONE`); (2) `ai/prompt.md`
  (new durable, task-agnostic facts); (3) `index.md` (`Active focus`, task status,
  annotated links); (4) `ai/feedback.md` (only if you have a drop or round-up).
- If read-only mode prevents file edits, put those updates at the end of your reply.
