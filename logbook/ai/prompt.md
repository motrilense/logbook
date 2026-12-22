# prompt.md — jump-in briefing for the agent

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

> One line: what this work package is.

## Zone 1 — Local: this workspace only
<!-- Paths, repos, local setup and conventions of THIS workspace. Not portable. -->

### What this is
### Map — where things live
<!-- Include pointers to longer analyses that stay in a task's playground/. -->
### Local commands
<!-- Commands tied to this machine or checkout: cd paths, local build/test runs. -->

## Zone 2 — Portable: how the systems work
<!-- Knowledge about the systems themselves, true outside this workspace: another
     workspace should be able to copy this zone as reference without inheriting our
     rules. No local paths, no hostnames or IPs, no workflow instructions.
     One-line entries; anything longer stays in a playground/ file, linked from
     Zone 1's Map. -->

### Mental model
### Proven commands
<!-- Commands that work anywhere and took effort to find. Keep them. -->
### Gotchas
