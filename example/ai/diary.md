# diary.md — login flake work package

<!--
WHAT THIS FILE IS
- Owner:     the AGENT. Written by the agent, for the agent.
- Purpose:   the "trail" — a time-ordered log of what actually happened.
- Direction: NEWEST ENTRY ON TOP (prepend, never append).
- Counterpart: the human's notes under `../tasks/` are the human's trail of the
             same work. Think of two people on the same project: each keeps their own
             account of the same events, from a different point of view, out of a
             different experience, in their own writing style. The two are companions,
             not copies.
- Promotion: when an entry hardens into a durable, task-agnostic fact, distil a
             one-line summary up into prompt.md and leave the full trail here.
- Record progress AND dead-ends — a closed-off path is progress worth logging.
- Status values: see the "Vocabulary" section of the logbook SYNC guide (`../SYNC.md`).
-->

<!-- Newest entry goes directly below this line. -->

## 2026-08-15 — Close-out: pruned my files, marked task DONE, wrote the post-mortem
Status: DONE (verified by 20/20 green CI on PR #212 and v1.4 tag)
Context: Human called the package done after the release tag and asked me to close it
out.
Findings:
- Marked `tasks/project` `DONE` in `../index.md` and cleared `Active focus`.
- Trimmed this diary: folded noisy step-by-step lines from 08-14 into the summary below.
- Reshaped `prompt.md` around the durable lesson — the async-redirect gotcha and load-loop
  repro are what a future task here needs.
Outcome / next: copied `templates/post-mortem.md` to `../post-mortem.md` and filled it in
from both trails + `../index.md`. Package closed; follow-up lives in `FLAKE-91`.

## 2026-08-15 — Replaced the fixed sleep with an explicit wait; CI green
Status: DONE (verified by 20/20 branch CI runs after PR #212)
Context: The human wanted the login e2e test to stop failing ~1 in 5 CI runs —
reliable CI, not elegance — and asked whether the session cookie could be missing on CI.
Findings:
- Checked `webapp/app/auth/`: the session cookie is written synchronously before the
  redirect; the redirect itself is driven by an async session write.
- Confirmed it is purely timing: looping the test with CPU pinned failed 4/20 at
  `time.sleep(1)`, while bumping the sleep to 3s passed 20/20. Answered the `Q:` inline in
  `tasks/project/login-flake.md`.
- Wrote `tasks/project/playground/fix-plan.md`, then swapped the sleep for
  `WebDriverWait(driver, 10).until(lambda d: d.current_url.endswith("/dashboard"))`.
Outcome / next: PR #212 merged; branch CI 20/20 green. Promoted the durable gotcha and
load-loop repro to `prompt.md`. Grep turned up the same sleep-then-assert shape in three
other e2e tests; flagged to the human as `FLAKE-91`, out of scope here.

## 2026-08-14 — Synced and read the failing test
Status: DONE (repro isolated to `webapp/tests/e2e/test_login.py:41`)
Context: Picked up the work package; goal is to stop the flaky login test.
Findings:
- Read `tasks/project/login-flake.md` and `tasks/project/context/ci-failure-4213.log`: the
  failure is an `AssertionError` on `current_url` (still `/login?next=/dashboard`), not an
  app exception — that points at the test, not the login code.
- Located the test at `webapp/tests/e2e/test_login.py:41`; populated `../index.md`.
Outcome / next: working hypothesis is a redirect timing race; next step is to reproduce
it under load.
