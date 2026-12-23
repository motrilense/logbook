# index.md — login flake work package

<!--
WHAT THIS FILE IS
- Owner:   the AGENT keeps it current. The HUMAN may add a line anywhere; the agent
           keeps it (it may annotate it, it never deletes it).
- Purpose: the single map of the package — where everything lives (URL and/or local
           path), what is live now, and every task with its status.
- Source:  the task indexes (tasks/*/index.md), the task notes and the conversations.
           The agent rolls task links and key paths up here.
- Rule:    never a bare link. Every entry = URL and/or local path + one line of what/why.
-->

Active focus: none — package closed 2026-08-15, see post-mortem.md

## Tasks
- [project](tasks/project/index.md) — DONE — fix intermittently-failing login e2e test in CI (closed 2026-08-15)

## Repositories
- [acme/webapp](https://github.com/acme/webapp) — local: `webapp/` — owns the login e2e suite (`webapp/tests/e2e/test_login.py`), auth/session code (`webapp/app/auth/`), and CI workflow (`.github/workflows/e2e.yml`).

## Issues & pull requests
- [FLAKE-88](https://acme.example.com/browse/FLAKE-88) — the ticket: login e2e flaky, blocks release tagging.
- [PR #212](https://github.com/acme/webapp/pull/212) — the fix: fixed sleep → explicit wait (`WebDriverWait`).
- [FLAKE-91](https://acme.example.com/browse/FLAKE-91) — follow-up: same fixed-sleep pattern in three other e2e tests.

## Documentation, references & notes
- [Selenium — waits](https://www.selenium.dev/documentation/webdriver/waits/) — why explicit waits beat fixed sleeps.
- [fix-plan.md](tasks/project/playground/fix-plan.md) — short pre-fix plan executed for PR #212.
- [ci-failure-4213.log](tasks/project/context/ci-failure-4213.log) — captured failing CI run #4213.
