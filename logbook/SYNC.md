# logbook — sync guide

> **Framework version:** `1.0.0-beta.1` (in development — not released yet)

`logbook` is a plain-text template framework for a human and an AI agent to keep a
shared, session-crossing record of a piece of work, so the agent can be handed the
work and pick it up cold.

This is the file both parties read to **get in sync**: the human reads it to set up
the work package, then points the agent at it so the agent learns the same layout.
It explains where each type of note goes and its function in the framework. Anyone
who has never seen logbook before should be able to copy the `logbook/` directory,
define the work package, prepare the workspace, and place notes correctly after
reading this once.

## Ownership and Purpose

A work package is one bounded piece of work (it may run for months, with
gaps). Inside it, notes split two ways at once:

- **by owner** — some files are the agent's, some are the human's;
- **by kind** — a durable *current picture*, a time-ordered *trail*, and a shared
  pool of *resources*.

Cross those two axes and you get the full set of files. They are listed here in the
order they usually come into play across a work package:

| File / dir                       | Owner                 | Kind                         | Written                  |
|----------------------------------|-----------------------|------------------------------|--------------------------|
| `SYNC.md`                        | Human/Agent           | the guide                    | reference / setup        |
| `AGENTS.md`                      | Agent                 | entry point (bootloader)     | read / auto-loaded first |
| `index.md`                       | Agent (human may add) | the map: focus, tasks, links | every turn               |
| `resources/`                     | Shared                | durable ground truth         | added as needed          |
| `tasks/<dir>/index.md` + notes   | Human                 | task map + trail             | top-down, as it goes     |
| `tasks/<dir>/context/`           | Human                 | raw material, spendable      | dropped in as needed     |
| `tasks/<dir>/playground/`        | Agent                 | drafts and deliverables      | freely                   |
| `ai/prompt.md`                   | Agent                 | current picture, two zones   | curated, kept short      |
| `ai/diary.md`                    | Agent                 | trail                        | newest on top            |
| `ai/feedback.md`                 | Agent→Human           | meta-channel                 | drops and round-ups      |
| `templates/`                     | Shared                | dormant                      | copied out when needed   |
| `confidential/`, `restricted/`   | Human                 | privacy rails                | local only               |

The two trails (`ai/diary.md` and the human's task notes under `tasks/`) describe
similar events from two points of view: the agent narrates for a future agent; the
human jots for themselves. They are correlated but need not match in tone or level
of detail.

## Layout

```
<work-package>/
├── SYNC.md                  # HUMAN/AGENT: the sync guide — full reference
├── AGENTS.md                # AGENT: single entry point (auto-loaded by harnesses)
├── .gitignore               # RAIL: keeps confidential/ and restricted/ out of git
├── .ignore                  # RAIL: hides restricted/ from content search
├── index.md                 # AGENT (human may add): focus, tasks, package links
├── resources/               # SHARED: specs, durable docs (curated by the human)
│   └── ABOUT.md             # placeholder
├── templates/               # DORMANT: copied out when needed
│   ├── post-mortem.md       # AGENT→HUMAN: close-out summary, copied when work ends
│   └── task/                # copied to tasks/YYYYMMDD_<slug>/ to open a task
│       ├── index.md         # HUMAN: task map (notes + links)
│       ├── context/ABOUT.md    # HUMAN: raw material, spendable
│       └── playground/ABOUT.md # AGENT: drafts and deliverables for this task
├── tasks/                   # one folder per task; project/ ships ready on day 1
│   ├── YYYYMMDD_<slug>/     # dated tasks (copied from templates/task/ when opened)
│   └── project/             # the package task (goal, scope, cross-task notes)
│       ├── index.md         # HUMAN: task map
│       ├── <notes>.md       # HUMAN: running execution notes (01-…, 02-…)
│       ├── context/         # HUMAN: raw logs and dumps for this task
│       └── playground/      # AGENT: drafts and deliverables for this task
└── ai/                      # the agent's own space: edit freely
    ├── prompt.md            # AGENT: current picture, two zones (local / portable)
    ├── diary.md             # AGENT: the trail — what happened, newest on top
    └── feedback.md          # AGENT: notes about how we work — drops and round-ups
confidential/                # local-only, gitignored; agent may read (see "Privacy")
restricted/                  # local-only, gitignored; agent must not open (see "Privacy")
```

Copy the contents of `logbook/` into your project and start in `tasks/project/` (see
"Tasks" below). Do not `git clone` this repository inside your project — copy only the
contents of `logbook/`.

## Tasks

Everything in a work package happens inside a task under `tasks/`. Dated tasks use
`YYYYMMDD_<slug>/` (the date the task opens, and a slug saying what it is).

- **`tasks/project/` ships ready and describes the package** (goal, scope, what is in
  hand, what is missing). It stays open while the package lives; meetings, 1:1s, and
  decisions that span tasks go there too. Because dated tasks start with digits, they
  sort above `project/`, keeping the active work at the top and `project/` as the
  anchor at the bottom. When a later task builds on something from `tasks/project/`,
  summarise that context in the new task or link to the note; when something recorded
  there becomes true across the whole package, promote it into `resources/` (and
  `ai/prompt.md`). For a two-day bugfix, `tasks/project/` is the whole package.
- **Open a new task when a separate thread shows up** — a new phase, a bug in the
  middle of a feature, or a support request. Create it from the template:
  ```bash
  mkdir -p tasks/YYYYMMDD_<slug> && cp -R templates/task/. tasks/YYYYMMDD_<slug>/
  ```
  (Using `/.` copies the contents and never nests a folder inside an existing one.)
- **Inside a task, `context/` and `playground/` split by owner.** The human drops
  collected raw material into `context/`; the agent puts generated plans, scripts,
  and drafts into `playground/` and never moves them between tasks.
- **Keep lifespans apart.** Spendable raw material (logs, captures, dumps that lose
  value when the task closes) goes into `tasks/<dir>/context/`. Material that
  outlives a task (specs, process docs, imported prompts) goes into `resources/`.
- **Closing a task.** When the human says a task is finished or dropped, the agent
  marks it `DONE` or `WONTDO` in `index.md`, promotes anything durable into
  `ai/prompt.md`, and moves `Active focus`. From then on the task folder is
  archive: read, not edited. Copying `templates/post-mortem.md` into the task folder
  is optional.

## Where and What to Write

Ask two questions: **who owns it** and **how long is it true**.

- A durable fact the agent needs to start cold (architecture, a command that works,
  a recurring gotcha) → **`ai/prompt.md`**, written by the agent.
- Something that just happened (a step taken, a result, a dead-end) that is worth
  keeping track of → **`ai/diary.md`** for the agent, **a note inside the active
  task** for the human.
- A draft, plan, script, or message for the human → **`tasks/<dir>/playground/`**,
  written by the agent.
- Where things live — a link to a repo (with its local path), a PR, a doc, or a
  notable file — always with one line of what/why, never a bare URL →
  **`tasks/<dir>/index.md`**, maintained by the human inside each task; the agent
  rolls package-level pointers up into **`index.md`** (alongside `Active focus` and
  task statuses).
- A spec or durable reference doc → **`resources/`** (shared); a spendable log,
  dump, or capture collected for one task → **`tasks/<dir>/context/`** (human).

Rule of thumb: if a note only makes sense inside one investigation (timestamps,
"then I tried X"), it belongs in a trail. If it stays true after the task closes,
it belongs in `ai/prompt.md` (agent) or `resources/` (shared material).

## How to Start

This is the one-time setup that initializes a new work package. Do the steps in
order.

**Human — set up the work package:**

1. **Read this guide.** It is written for human and agent alike.
2. **Describe the package in `tasks/project/`.** Add a note there describing what the
   work aims to achieve, what is already in hand, and what is still needed. Remember
   that code is a means to fulfil a project, not the product itself — it only captures
   one point of view of reality. It is up to the person driving the work package to
   build that context from their interactions with stakeholders.
3. **Drop reference material and prime the task map.** Put durable specs in
   `resources/` (or spendable logs in `tasks/project/context/`), and add annotated
   links to `tasks/project/index.md`.

**Handoff (same entry point on Day 1 and every session after):**

4. **Open your agent inside the logbook folder** (`AGENTS.md` loads on its own) or
   start any new thread with the same line:
   ```text
   Sync by reading @logbook/AGENTS.md
   ```
   (Add `Task: @logbook/tasks/<dir>/` or a specific note when you already have a task
   ready.)

**Agent — initialize the package (first session only):**

5. When `ai/prompt.md` is still the empty template, `AGENTS.md` sends the agent here,
   to `resources/`, and to `tasks/project/` so it can distil a task-agnostic picture
   into `ai/prompt.md` and seed `index.md` (`Active focus`, `tasks/project/`, and
   package-level links). Future sessions onboard from `ai/prompt.md` and `index.md`
   without re-reading `tasks/project/`.

## The Working Loop

Setup happens once. From then on, every new agent thread uses the same `AGENTS.md`
entry point: sync with the project (`ai/prompt.md` + `index.md`), reply with a brief
orientation check-in, then go straight to the given or active task. `ai/diary.md` is
consulted only when resuming prior work on that task or checking past decisions —
skipping it on a brand-new task keeps context clean.

**Human — keep the trail moving:**

- Record actions and status in notes inside the active task (`tasks/<dir>/`) —
  decisions taken in meetings, blockers hit, scope changes. Notes that span tasks
  go in `tasks/project/`: summarise or link them when another task depends on them,
  and promote anything that transcends individual tasks into `resources/`.
- Drop raw material for the task into `tasks/<dir>/context/` (or durable specs into
  `resources/`). Terminal output, JSON, or CI logs longer than ~30 lines belong in
  `context/` with a one-line annotated link in the note — don't bury two lines of
  intent inside a huge paste.
- Add any new relevant links to the task's `index.md` (or add a line directly to
  `index.md` — the agent keeps it).
- Keep sensitive or private material in `confidential/` or `restricted/` rather than
  normal notes (see **Privacy** below). Keeping the trail takes discipline, but the
  information passes through you either way — the work cannot progress without it.

**Handoff — request the agent:**

- Inside a task note, separate a new request with a `---` divider or mark it with a
  `> [task for agent]` callout, and point the agent at the task folder or note (if
  you don't name a specific block, the agent takes the last unanswered one in the
  active task).
- For a quick question inline in a note, write `Q: <question>` — that counts as an
  explicit request for the agent to add a 1–3 line `A:` right below it, pointing to
  `ai/diary.md` for detail.

**Agent — work the request:**

- After syncing from `ai/prompt.md` and `index.md` (and printing the brief `synced:`
  check-in), read the given task note and its `context/` (plus any linked `resources/`
  or prior notes). Check `ai/diary.md` only if resuming prior work or verifying a past
  decision/dead-end.
- Execute the task, put any drafts in `tasks/<dir>/playground/` (only editing other
  task files when explicitly requested), analyse the outcome, and update
  `ai/diary.md`, `index.md`, and/or `ai/prompt.md` accordingly.

Then control returns to the human, and the loop repeats.

## Closing a Work Package

When the work is finished — or parked for good — the human triggers a **close-out**.
The point is to leave the package clean and to hand the human a readable retrospective.
The human asks the agent to close it out; the agent then does two things, in order.

**1. Prune the agent's own files.** With everything learned across the work package,
the agent revisits its notes for a future reader that is *itself*:

- `ai/prompt.md` — leave only perdurable, task-agnostic facts about this workspace;
  strip out noise and detail specific to individual tasks.
- `ai/diary.md` — compact or simplify entries that ballooned into small steps, while
  keeping the trail complete. Nothing worth revisiting is lost, just tightened.

**2. Write the close-out summary.** Copy `templates/post-mortem.md` to the workspace
root and fill it in — the one file the agent writes *for the human*. It reads
`index.md`, the human-owned task notes and task `index.md` files under `tasks/`, and
where needed `resources/` and `tasks/*/context/`, to reconstruct how the work went;
it does **not** modify those human files. The agent supplies the pattern-finding and abstraction, but
writes in the human's tone (mirror the task notes) so the human can skim it with a low
entry barrier. Its own header explains what each section should hold.

The result is a helicopter view the human can read end to end to see what happened and
why — a standard software post-mortem, kept useful rather than ceremonial.

## Privacy

Instead of relying on manual redaction under pressure, `logbook` ships `.gitignore` and
`.ignore` rules for two local-only folders (create them only when you need them):

| Where | Committed | Agent | What goes there |
|---|---|---|---|
| everything else | yes, if the workspace is in git | reads and writes per ownership | anything you would be fine pushing |
| `confidential/` | no | may read | internal names or IPs, unredacted logs, unreleased specs, client data |
| `restricted/` | no | must not open, list or search | personal notes, or material that could bias the agent (e.g. a reference solution, evaluation rubric, unpublished results, or opinions you don't want steering it) |

Three rules:
1. Never copy a literal value out of `confidential/` into another file. Write a pointer
   instead: `<see confidential/FILE>`.
2. Neither folder is a sandbox. `confidential/` is readable by the agent by design (so
   its contents may be sent to a model provider). `.gitignore` only stops git, and
   `.ignore` only hides `restricted/` from content search — some tools still list its
   file names, and a shell command can read it. **Keys, tokens and passwords do not go
   in the workspace at all.**
3. If you are not sure, it goes in `confidential/`.

## Vocabulary

`logbook` uses one small set of status words — a single lifecycle you can put on
anything you track: a checklist item, a sub-task, or a diary / task-note entry.

| Word      | Meaning                                                  |
|-----------|----------------------------------------------------------|
| `TODO`    | identified, not started                                  |
| `ONGOING` | in progress / still open                                 |
| `BLOCKED` | cannot proceed; waiting on something external (say what) |
| `DONE`    | finished, with something that verified it                |
| `WONTDO`  | deliberately dropped (record why)                        |

The happy path is `TODO → ONGOING → DONE`; `BLOCKED` and `WONTDO` are the two ways
out. Where it shows up:

- On a **checklist or plan**, tag each item with its state.
- On a **diary or task-note entry**, the `Status:` line records where that thread
  stands right now — usually `DONE` (you finished and something verified it) or
  `ONGOING` (still open), sometimes `BLOCKED` or `WONTDO`. You rarely file an entry
  for a `TODO`, because writing one means you have already started.

`DONE` means exactly one thing everywhere — *finished and verified* — so there is no
second axis to keep straight.

## Worked Example

See [`example/`](https://github.com/motrilense/logbook/tree/main/example) in the
framework repository (not copied into workspaces) for a small, single-task work
package (fixing a flaky login e2e test, taken from open to closed). The human describes
the issue in `tasks/project/`, seeds its `index.md`, and drops a failing CI log into
`context/`; the agent syncs, updates the root `index.md`, plans the fix in `playground/`, fixes
the flake, logs both trails, promotes the durable gotcha into `ai/prompt.md`, and
closes the package out in `post-mortem.md`. Notice the contrast in voice: the human's
notes are terse scratch, the agent's entries are structured, and the post-mortem is
the agent writing back in the human's tone.
