# feedback.md — the agent's notes about how we work

<!--
WHAT THIS FILE IS
- Owner:     the AGENT. Written by the agent, for the human.
- Purpose:   the agent's voice as co-designer of how we work together: the framework,
             the files, the handoffs. Not about the task itself.
- Not a ritual: unlike prompt.md (curated) and diary.md (every turn), write here only
             when there is something to say. Weeks without an entry are fine. Never
             invent praise or a complaint to fill a field.
- Kinds:     DROP — one observation, the moment it shows up: something that just works,
             a struggle, a missing piece, a way we interact that doesn't fit.
             ROUND-UP — after finishing (or abandoning) a long or hard chunk of work:
             a rounded look back at how it went.
- Direction: NEWEST ENTRY ON TOP (prepend, never append). Date every entry: the point
             may be timeless, but the date tells where it came from.
- Use:       the human reads it between iterations and folds it into the next version
             of the workspace (or of logbook itself).
-->

<!-- Entry templates:

## YYYY-MM-DD — <short title>
<the observation, and why it matters. One topic per entry.>

## YYYY-MM-DD — Round-up: <the chunk of work>
What worked:     <keep doing this>
What was rough:  <what got in the way, and why>
What I'd change: <for the next iteration>
(Leave out any line with nothing real to say.)

-->

<!-- Newest entry goes directly below this line. -->

## 2026-08-15 — CI log without runner load numbers
`ci-failure-4213.log` showed the failing assertion clearly, which saved time, but had no
CPU/load context from the CI runner. Dropping a quick note on runner load alongside a
timing-sensitive failure log would rule out local-vs-CI environment differences even faster.
