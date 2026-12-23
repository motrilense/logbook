# prompt.md — login flake work package

<!--
WHAT THIS FILE IS
- Owner:  the AGENT. Written by the agent, for the agent: you write and curate
          this file; the human rarely touches it.
- Purpose: the "current picture" — durable, curated, and TASK-AGNOSTIC. Mutable
           task state (what is in flight right now) lives in `../index.md`
           (`Active focus`), not here.
- Read:   FIRST, at the start of every session, to get back in sync with the
          work package before doing anything else.
- Filter: before adding anything ask "would this still be true and useful on an
          unrelated future task in this same work package?" If no, it is a diary
          entry, not a line here. Keep this file short — an overgrown prompt.md
          is worse than a short one.
- Zones:  keep local workspace paths/commands (Zone 1) separate from portable
          knowledge about the target systems (Zone 2), so Zone 2 can be copied
          into another workspace as reference without leaking our local rules.
- Name:   "prompt" is historical — this began as a reusable prompt for the agent.
          Treat it as the onboarding briefing, not an LLM instruction file.
-->

> Make the intermittently-failing login end-to-end test reliably green in CI.

## Zone 1 — Local: this workspace only
<!-- Setup, conventions, and commands of THIS workspace. Not portable.
     Repos, local checkout paths, and links live in `../index.md`, not here. -->

### What this is
Work package in `webapp` to stop `test_login_redirects_to_dashboard` from failing ~1 in 5
CI runs so release v1.4 can be tagged (reliability only, no login redesign).

### Local setup & commands
- Run just the login redirect test: `pytest webapp/tests/e2e/test_login.py -k redirects`.

## Zone 2 — Portable: how the systems work
<!-- Knowledge about the systems themselves, true outside this workspace: another
     workspace should be able to copy this zone as reference without inheriting our
     rules. No local paths, no hostnames or IPs, no workflow instructions.
     One-line entries; anything longer stays in a playground/ file, linked from
     `../index.md`. -->

### Mental model
- The login redirect is driven by an async session write after the synchronous session
  cookie is set, so redirect latency depends on runner load.

### Proven commands
- Reproduce a timing flake locally: loop the test with the CPU pinned — isolated runs
  pass on fast machines, so load is what surfaces the race.

### Gotchas
- E2e redirects are async: never assert on `current_url` right after a fixed `sleep`.
  Poll with `WebDriverWait(driver, 10).until(...)` for the expected URL; fixed sleeps pass
  locally and flake under CI load.
