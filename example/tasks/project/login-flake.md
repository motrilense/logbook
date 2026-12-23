# login-flake.md — human notes

<!--
WHAT THIS FILE IS
- Owner:       the HUMAN. Written by the human, for the human.
- Purpose:     running execution notes for this task.
- Direction:   TOP-DOWN (oldest first, newest at the bottom).
- Counterpart: ../../ai/diary.md is the agent's trail of the same work. Same events,
               two points of view — companions, not copies.
- No tidiness rules: scratch space. Agent reads it, edits only when explicitly requested.
-->

login e2e test keeps going red in CI, ~1 in 5 runs. passes fine locally so I can't
even see it, which is half the problem. blocking the release tag, really annoying.
grabbed the failing CI log off the runner and dropped it in context/. handing it to
the agent — told it I don't care about elegance, I just want CI reliably green.

---

agent reckons it's a timing race in the *test*, not login: a hard-coded 1s wait for
the redirect that's too short when the CI box is under load. makes sense, the runners
are slow and it never shows up on my machine.

Q: could it be the session cookie not being set on CI, rather than timing?
A: No — the cookie is written synchronously before the redirect; bumping the sleep to
3s under pinned CPU made it pass 20/20 (details in `../../ai/diary.md`).

> **2026-08-15 — release cut-off is Friday**, so this needs to land today.

told it to go ahead and swap the sleep for a proper wait. (side note to self: the
payments suite smells like it has the same fixed-sleep problem — sweep it some other
time.)

---

fix merged in PR #212, reran the branch CI 20x and it's all green.

> **2026-08-15 — release v1.4 tagged.** flake gone, we're unblocked.

agent flagged 3 more e2e tests with the same sleep pattern — not touching them now,
opened FLAKE-91 to track separately. asked it to close the package out: tidy its own
notes and write the post-mortem.
