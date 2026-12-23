# project — login flake work package

<!--
WHAT THIS FILE IS
- Owner:   the HUMAN. Written by the human, for the human.
- Purpose: the home task of this work package — describe the package here (goal,
           scope, what is in hand, what is missing). It stays open while the
           package lives; meetings, 1:1s, and decisions that span tasks go here too.
- Notes:   write them next to this file, one per topic or per session
           (01-<slug>.md, 02-…). No tidiness rules: they are your scratch space.
- Agent:   reads this folder to seed ai/prompt.md on Day 1; writes freely in
           playground/, and only edits other files here when explicitly requested.
           It copies links up to the root index.md.
-->

## Notes
- [login-flake.md](login-flake.md) — running notes on the flaky login e2e test and fix.
- [context/ci-failure-4213.log](context/ci-failure-4213.log) — failing CI run #4213 off the runner.

## Links
- [acme/webapp](https://github.com/acme/webapp) — the app that owns the flaky login test.
- [FLAKE-88](https://acme.example.com/browse/FLAKE-88) — the ticket: login e2e flaky, blocks release tagging.
- [PR #212](https://github.com/acme/webapp/pull/212) — the fix: fixed sleep → explicit wait.
- [FLAKE-91](https://acme.example.com/browse/FLAKE-91) — follow-up: same sleep pattern in three other e2e tests.
- [Selenium — waits](https://www.selenium.dev/documentation/webdriver/waits/) — why explicit waits beat fixed sleeps.
