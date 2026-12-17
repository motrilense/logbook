# post-mortem.md — the close-out summary

<!--
WHAT THIS FILE IS
- Owner:  the AGENT writes it, the HUMAN reads it. This is the one file the agent
          authors *for the human*, not for a future agent.
- Purpose: the close-out — a one-time retrospective produced when a work package is
           finished (or parked for good). It is the helicopter view of how the work
           went and what happened along the way.
- When:   filled in last, as part of the "close-out" action (see the "Closing a
          Work Package" section of SYNC.md). Do it AFTER pruning `ai/prompt.md` and
          `ai/diary.md`, so the picture is clean before you summarise it.
- Use:    copy to the workspace root at package close-out (or into a task folder to
          close that task), then fill it in. Do not edit the template.
- Source: build it from both trails (`ai/diary.md` and the human's task notes),
          the map (`index.md`), and `resources/`. You READ the human-owned files to
          gather the story; you do NOT modify them. To close a single task, read that
          task's folder and the diary entries about it.
- Voice:  you do the pattern-finding and abstraction, but write in the HUMAN's tone
          — mirror the wording and register of the task notes. The target reader
          is the human, so keep the entry barrier low: plain, honest, skimmable.
          Favour a short narrative over a metrics dump.
- Note:   a post-mortem is standard practice in software projects. Keep it useful,
          not ceremonial — cut any section that has nothing real to say.
-->

## Summary
<!-- 3–5 sentences: what the work package set out to do, and how it actually ended.
     If the reader stops here, they should still know the outcome. -->

## What this was
<!-- The goal and scope of the work package. What it touched, and why it existed. -->

## Timeline
<!-- The few milestones that matter, oldest first. Date + one line each.
     Not every step — just the turns the story hinged on. -->

## Outcome
<!-- What shipped and what did not. State it plainly with the vocabulary:
     DONE / WONTDO / BLOCKED, and what verified the DONE parts. -->

## What went well
<!-- The things worth repeating on the next work package. -->

## What was hard / went wrong
<!-- Blockers, dead-ends, wrong turns. Be honest — this is the reusable part. -->

## Decisions & trade-offs
<!-- The calls that shaped the work, and why they were made over the alternative. -->

## Lessons & what to do differently
<!-- The distilled takeaways. What a future work package should carry over or avoid. -->

## Open threads & follow-ups
<!-- Anything deferred, dropped (WONTDO), or still BLOCKED at close, so nothing is
     silently lost. Point at where it lives if it moves elsewhere. -->

## References
<!-- The handful of links that matter for anyone revisiting this later: key entries
     from index.md, the decisive resources, PRs/tickets. Never a bare URL. -->
