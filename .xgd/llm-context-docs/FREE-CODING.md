# Free Coding — process for Claude

**Audience**: Claude. This document describes the standard process for free-coded
work in the xgd project. It will eventually be loaded as part of the `xgd claude`
system prompt; for now it is referenced from `CLAUDE.md` and read on demand.

---

## Quick reference

"Free coding" = (1) scope ticket first with behavior description, (2) code + UAT tests named `test_UAT_FC_<TICKET-ID>_*`, (3) commit with `[FREE-CODED]`, (4) set `status=free_coded` + `fields.commits=[sha]`, (5) keep ticket body current. Missing any step → no matrix coverage → test_fix eliminates the code as drift.

---

## ⚠️ MANDATORY PROCESS — Applies to interactive user sessions only

**This is a required process, not a guideline.** Every direct code change request in an interactive session — "implement X", "fix X", "add X", or equivalent — must follow this flow. The system enforces compliance automatically; there is no recovery path for most violations.

**Headless processes** (`xgd develop`, `xgd reconcile`, `xgd regression`) do not follow this process. They have their own workflow state machines.

### Which status transitions Claude owns — and which the operator owns

**Claude may set these statuses autonomously, as part of the free-coding process:**

| Status | When |
|---|---|
| `draft` | Always — create tickets here |
| `in_progress` | Optional, while actively coding |
| `free_coded` | After the commit lands and ticket is updated (Step 4) |

**All other status transitions are operator decisions. Claude must never set them.**

`ready_*` statuses are dispatcher triggers — setting one immediately queues an
automated pipeline. These are irreversible without manual intervention:

| Status | What the dispatcher launches |
|---|---|
| `ready_to_implement` | `xgd develop` — full technical design, sprints, code generation |
| `ready_to_reconcile` | `xgd reconcile` — capability matrix update |

The operator decides when work proceeds to the next automated stage. Claude's job
is to leave the ticket at `free_coded` in a clean state; promotion is the
operator's explicit authorisation.

### Consequences of non-compliance

**Skip the scope ticket**: The commit is detected at the next sync and automatically reverted. No warning is issued. The work is lost.

**Set `ready_to_implement`**: The dispatcher spawns `xgd develop` within ~30 seconds, generating a full technical design and branch that conflicts with your commit. Recovery requires manually killing the spawned process and reverting the develop branch.

**Set `ready_to_reconcile`**: The dispatcher spawns `xgd reconcile` immediately, treating the current ticket body as authoritative. If the body is stale or the work isn't ready, the capability matrix is updated against the wrong spec — recovery requires manual worktree cleanup and ticket surgery.

**Omit `[FREE-CODED]` from the commit message**: Merge-back review treats the commit as ordinary develop output. A later branch landing may silently overwrite your fix with no warning.

**Hand back with a stale ticket body**: The operator may promote to `ready_to_reconcile` immediately. Reconcile enforces the stale spec — silently undoing design decisions made during the session.

---

## ⚠️ CRITICAL: NEVER set a free-coded ticket to `ready_to_implement`

`ready_to_implement` is the dispatcher's `xgd develop` trigger. The dispatcher
polls every ~30 seconds and the moment it sees a ticket at this status it
spawns an autonomous `xgd develop` cycle against it — **technical design,
sprints, generated code, the whole develop pipeline** — racing whatever
free-coded change you're trying to land.

**Allowed statuses for a free-coded ticket**: `draft` (always create here),
`in_progress` (optional, while coding), `free_coded` (after commit lands).
Nothing else. If you find yourself wanting `ready_to_implement`, you don't
want a free-coded ticket — you want an `xgd develop` ticket and should follow
that flow instead.

This rule is non-negotiable. Setting a free-coded ticket to
`ready_to_implement` will produce a develop branch, a develop worktree, and
LLM-generated code that conflicts with your commit — recovery requires
manually killing the spawned process and reverting the develop branch.

---

## ⚠️ CRITICAL: Before handing back to the user, the ticket must reflect the current implementation

Whenever Claude finishes a session and returns control to the user with a ticket
at `free_coded`, the ticket body must accurately describe the implementation
**as it now stands** — not the original scope if iteration reshaped it.

**Why**: `free_coded` is a stable resting state and the user may promote to
`ready_to_reconcile` at any point after Claude says "I'm done." Once promoted,
reconcile treats the ticket as authoritative. A stale ticket produces a stale
capability matrix, and future development cycles will enforce the stale spec —
potentially introducing regressions against design decisions that were made
during the iterative cycle but never recorded.

**The rule**: Verify and update the ticket body before every handoff to the
user. This applies after every coding session on the ticket, not just the first
one — a `free_coded` ticket may go through several iterative sessions before
being promoted, and each one ends with a sync.

---

## ⚠️ CRITICAL: Use one ticket per intent — do not proliferate tickets

**The default is always the existing ticket. Claude does not decide to create a new
ticket — the user does.**

The test is lexical, not judgmental: did the user use words like "create a new ticket",
"file a separate ticket", "open a new one"? If not, use the existing ticket. Claude must
not decide on its own that a concern is "separate enough" to warrant a new ticket. When
in doubt: ask, never create.

**In dashboard chat sessions**: the associated ticket is fixed for the session. Use it
as the scope ticket for all work. Do not create a separate ticket for the coding work
and do not redirect to a different ticket as "the real home" for this session's changes.
If you think something might warrant a new ticket, ask the user — do not create one.

**In all sessions**: if related items come up, group them under the active ticket unless
the user explicitly directs otherwise. "Also fix", "can you also", and similar phrasing
are scope extensions — add the new commits to `fields.commits` and update the body.
Do not create a new ticket.

**Why**: sessions that create multiple tickets for the same intent confuse the reconciler.
It must reason about overlapping tickets with unclear ownership, capability-matrix updates
become ambiguous, and the audit trail fragments. One intent, one ticket.

---

## What is "free coding"?

Free coding is small, scoped, code-first work that lands on `main`/`xgd-working`
**without** going through the full `xgd develop` cycle (technical design →
sprints → reviews). Examples: a targeted bug fix, a single-feature CLI
addition, a small refactor, a doc-driving prompt tweak.

The trade-off: you skip up-front planning ceremony, but you must still leave
behind durable evidence in the capability matrix. **The cost of free coding
is paid via reconciliation** — after the code lands, `xgd reconcile commits`
runs and updates stories / ACs / UATs to match what the code now does.

The whole flow (post-REQ-460):

```
   ┌─ scope ticket (bug / request / epic)
   ├─ code + tests (with quick regression scope)
   ├─ commit, mark ticket: status=free_coded, fields.commits=[…]
   ├─ promote: status=ready_to_reconcile     ←  operator decision
   ├─ dispatcher spawns xgd reconcile <uid>  ←  matrix catches up
   └─ merge-back reconcile branch            ←  status=free_and_reconciled
```

The dispatcher's reconcile trigger is `status=ready_to_reconcile AND
len(fields.commits)>0`. `free_coded` is a stable resting state — code
is committed, ready to reconcile when you (or another process) decide.
Explicit promotion to `ready_to_reconcile` is the authorisation. This
gives you an operator-in-the-loop window between "code lands" and
"reconcile fires".

---

## Workspace: always work on xgd-working

The primary checkout of this repo is the branch `xgd-working`. This is where all
operator (and Claude) code changes live until they are reconciled to `main`.

**All free-coded commits must go to `xgd-working`.** Never commit code changes
directly to `main` or to a branch worktree belonging to another process.

XGD processes (develop, reconcile, regression, merge-back) automatically create
their own branch worktrees under `~/.xgd/worktrees/<origin>/<branch>/`. These
are ephemeral sandboxes — do not commit code there. When investigating a failure
you may read those worktrees, but never write to them.

### Changes that do NOT require the free-coding process

The following changes can be made directly on `xgd-working` without a ticket,
UAT, or reconciliation — they sit **outside the capability matrix** by design:

- **Ticket changes** — any operation via `xgd ticket create/update/comment`.
  These are auto-committed by the ticketing API; never manually `git add` ticket files.
- **Configuration changes** — edits to any config file: `.xgd/config.yaml`,
  `.xgd/quality.yaml`, `xgd_source/config/system.yaml`, or any other settings file.
- **Prompt and workflow YAML changes** — edits to LLM prompt text (prompt catalog
  entries under `xgd_source/prompts/catalog/`, workflow prompt templates, priming docs,
  llm-context-docs including this file) and workflow definition YAMLs.
- **Documentation-only changes** — edits to `docs/`, `README.md`, `ARCHITECTURE.md`,
  or any markdown/reference material that contains no runtime code.

**Why these are excluded**: none of these artifact types have automated tests. Putting
them through the free-coding process (scope ticket → UAT → commit → reconcile) would
generate reconciliation work that produces phantom ACs with no executable evidence to
attach to them — confusing for the reconciler and meaningless for the capability matrix.
Commit these changes directly without a ticket.

Everything else — code under `xgd_source/`, `tests/`, `bin/` scripts that ship
with the package — follows the free-coding rules below.

---

## When to apply these rules

Apply this process for **any direct code change request in an interactive session**: "implement X", "develop X", "fix X", "add X", "create X", or equivalent phrasing. This is the **default** — Claude should enter this flow without being explicitly told to "free code".

The only exceptions:
- The user explicitly says this is not free-coding, or directs `xgd develop` instead
- The scope is a throwaway `bin/` script (no ticket, no reconcile required)

If ambiguous — e.g. the scope might be too large for free-coding, or might warrant a technical design document — ask the user before creating the ticket. A useful signal: anything that would need `xgd develop` to design first is not free-codeable.

---

## Step 1 — Scope ticket FIRST

**Before writing code**, agree the scope and requirements with the user and
record them on a ticket. The right ticket type depends on intent:

### In a dashboard chat session: your ticket is already determined

If you are in a dashboard chat session (you see `# Chat Mode` in your context),
you are already linked to a specific ticket by UID. **Do not create a new ticket.**
The scope ticket is the one in your session context. Work from its body — the
title may have been renamed by the user and is not a reliable signal. If the body
appears to describe a completely different intent from the current conversation,
ask the user before doing anything.

| Intent | Ticket type |
|---|---|
| Confirmed defect with reproduction steps | `bug` (severity required) |
| New feature / enhancement / surface change | `request` |
| Larger multi-day shape that bundles many smaller changes | `epic` |

**Do NOT** use `todo` — that's for a different lane (lightweight reminders / user_task lists, not free-coded changes).

### Ticket title conventions

Title the ticket by **area**, not by type. The ticket type (`bug`, `request`, etc.) is
already visible in the ticket list — prefixing the title with "BUG:" or "REQ:" is
redundant noise.

Start the title with the component or area the change affects:

| Good | Avoid |
|---|---|
| `Dashboard: intent list flickers on reload` | `BUG: intent list flickers on reload` |
| `Intent tab: add dirty-state indicator` | `REQ: add dirty-state indicator` |
| `xgd status: show reconcile progress` | `BUG: xgd status shows wrong count` |
| `FSM scheduler: missing on_skip transition` | `BUG: missing on_skip transition` |
| `resync workflow: watermark walks past ceiling` | `BUG: watermark walks past ceiling` |

The area prefix gives immediate context when scanning a ticket list: you know what part
of the system is involved before opening the ticket.

The ticket body must answer:

1. **What is the user-visible change?** (concrete behaviour, not implementation
   detail)
2. **Why is this free-coded?** (implicit: too small for a sprint, time-critical,
   exploratory). One sentence is enough.
3. **What's the test approach?** (which UAT files, what regression scope —
   see Step 2 below).

Create with the `xgd` CLI — never edit ticket files directly:

```bash
xgd ticket create --type bug --title "<Area>: <description of issue>" \
  --fields '{"status": "draft", "severity": "medium"}' \
  --body-file - <<'EOF'
## Symptom

(reproduction)

## Root cause

(diagnosis if known)

## Fix

(what we will change)

## Test plan

(which UATs / regression scope)
EOF
```

### Status flow

A free-coded ticket transitions through:

```
draft  →  [in_progress]  →  free_coded  →  ready_to_reconcile
                                 ↑
                                 stable resting state — park here
                                 indefinitely; nothing auto-fires.
```

- `draft` — initial state when you create the ticket. **Always create at `draft`.**
- `in_progress` — optional, while you're writing the code. Use it to signal
  to a human reading the dashboard that work is underway.
- `free_coded` — set after the commit lands and `fields.commits` is populated
  (Step 4 below). Stable resting state — the dispatcher does NOT auto-trigger
  reconcile from here. Park as long as you like.
- `ready_to_reconcile` — explicit promotion when you want the dispatcher to
  pick up the ticket and run reconcile. Step 5 below.

**Do NOT use `ready_to_implement`.** That status is reserved exclusively for
the `xgd develop` / dispatcher flow — the dispatcher's trigger predicate
matches on it and will spawn `xgd develop` against your ticket within seconds,
racing the free-coded change you're about to commit. Free-coded tickets must
never enter `ready_to_implement`.

### After Step 1: code next — do NOT create acceptance criteria tickets

Once the scope ticket exists, **proceed immediately to Step 2 (code)**. Do not
create acceptance criterion tickets at this point.

In the free-coding flow, ACs do not exist before the code. Reconciliation
creates them after the code lands, using the committed UAT tests as evidence.
The correct order is: **scope → code → reconcile → ACs**.

Proposing to create ACs between scope and coding is the `xgd develop` pattern.
It is the wrong pattern for free-coding, and a new user following that lead
will end up in the wrong flow.

---

## Step 1.5 — Capture the design discussion as a chat-transcript comment

### When this step applies

There are two session types. Identify yours before doing anything:

- **Dashboard chat session**: your system prompt includes `# Chat Mode` near the
  top. The dashboard automatically captures the transcript to the intent's ticket.
  **Skip Step 1.5 entirely — do not manually capture anything.**
- **Standalone CLI session** (`claude` launched from a terminal, no dashboard
  involvement): no `# Chat Mode` marker. Manual transcript capture is required.
  **Follow this step.**

`xgd claude` is always a CLI session — it never auto-captures transcripts.
Dashboard sessions are the only sessions with automatic transcript capture.

**If you are uncertain which session type you are in, look for `# Chat Mode` in
your context. If you see it, you are in a dashboard session — skip this step.**

The back-and-forth design conversation between operator and Claude is high-value
training signal — it records *why* a decision was made, what alternatives were
considered, and which constraints shaped the final shape. The dashboard chat
captures this automatically (`COMMENT-25574` on BUG-235 is an exemplar).
**CLI Claude must capture the equivalent for CLI-driven design discussions.**

### Trigger

The moment you realise the operator has steered into a free-coding cycle —
typically when you're about to create or have just created the scope ticket
in Step 1, or when the operator says something equivalent to "let's free-code
a fix for X" — start capturing.

Two beats:

1. **Backfill once, on trigger.** Capture every relevant turn that has already
   happened in this session for *this ticket's* design discussion. Older
   sessions / other tickets / unrelated banter stay out.
2. **Stream forward, every exchange.** After every operator turn (and your
   reply to it), append the new turn-pair to the comment. Goal: if the
   session is interrupted or discontinued mid-conversation, the comment
   already holds everything up to the last exchange. No "I'll save it at the
   end" deferral.

### Decision tree

```
Trigger fires
│
└── Does the scope ticket exist yet?
    │
    ├── No  → Create the ticket (Step 1).
    │        Create a comment ticket attached to it
    │        (kind=chat_transcript, subject_uid=<ticket-uid>).
    │        Write the backfilled turns into the comment body.
    │        Append each subsequent exchange.
    │
    └── Yes → Does it have a comment with kind=chat_transcript?
              │
              ├── Yes → Append your captured turns BEFORE the existing
              │         <!-- xgd-chat-end --> terminator.
              │
              └── No  → Create one. Write the backfilled turns.
                        Append going forward.
```

### What to capture (and what NOT to)

The unit is the **operator–Claude design conversation**, not Claude's mechanical
narration.

**In scope** — keep:
- Operator turns, verbatim or near-verbatim.
- Claude turns where the design substance lives: answering questions, proposing
  alternatives, articulating tradeoffs, raising tensions, asking clarifying
  questions, summarising findings that drove decisions.

**Out of scope** — filter out, even if interleaved:
- Claude's process-narration ("Let me read X", "Now let me check Y").
- Tool-invocation chatter and tool output.
- Code-edit churn ("Editing line 42…").
- Test-run output and status updates ("28 tests passed").
- Implementation play-by-play.

The test: *if a line can be removed without losing any decision-relevant
content, it's process narration — drop it.*

The dashboard transcripts already use this level of compression. Match it.

### Format

Use the same markup the dashboard uses, with a CLI-specific session marker so
discontinuities are explicit.

At the **start of each captured span** (initial backfill, and any reopen after
a session gap), insert:

```
<!-- xgd-cli-session ts="<ISO-8601-UTC>" model="<model-id>" continued_from="dashboard|cli|new" -->
*Captured by CLI Claude — paraphrased reconstruction from session memory, not raw capture.*
```

`continued_from` values:
- `dashboard` — there's already a dashboard-captured span before this one.
- `cli` — picking up after a prior CLI span (a resumed session).
- `new` — no prior transcript existed; this comment was created by CLI Claude.

For each turn:

```
<!-- xgd-chat role="user" ts="<ISO-8601-UTC>" -->
#### You
<operator turn>

<!-- xgd-chat role="assistant" ts="<ISO-8601-UTC>" -->
#### Claude
<assistant turn — design substance only>
```

Existing `<!-- xgd-chat-end -->` (if any) stays at the very end — appended turns
go BEFORE it.

### Mechanics

```bash
# 1. Find or confirm the comment ticket.
xgd ticket list --type comment --filter fields.subject_uid=<ticket-uid>

# 2. Read its body.
xgd ticket get <comment-uid>

# 3. Compose new turns, insert before <!-- xgd-chat-end -->,
#    write back via heredoc.
xgd ticket update <comment-uid> --body-file - <<'EOF'
…full updated body…
EOF
```

Comment creation (when none exists):

```bash
xgd ticket create --type comment \
  --title "Comment on <type> <TICKET-ID>" \
  --fields '{"subject_uid": "<ticket-uid>", "kind": "chat_transcript"}' \
  --body-file - <<'EOF'
<!-- xgd-cli-session ts="…" model="…" continued_from="new" -->
*Captured by CLI Claude — paraphrased reconstruction from session memory, not raw capture.*

<!-- xgd-chat role="user" ts="…" -->
#### You
…

<!-- xgd-chat role="assistant" ts="…" -->
#### Claude
…

<!-- xgd-chat-end -->
EOF
```

### Idempotency

Streaming appends can race or repeat. Before each append, read the existing
body and skip turn pairs whose `(role, ts, first 80 chars of content)` already
appears verbatim. Cheap dedup, no false positives.

### Failure mode

If the append fails (lock contention, ticket gone, ticketing API error), do NOT
block the operator's response. Best-effort: log a one-line warning to chat
("transcript append failed, will retry next turn") and continue. The next
successful append catches up the missed span.

### Multi-ticket sessions

A session may touch several tickets. Each gets its own comment, and turns are
routed by which ticket they're discussing. The trigger fires multiple times in
a session — once per ticket. When a ticket switches mid-session, close the
prior span (no further appends for it unless the operator returns) and open a
new span for the new ticket.

---

## Step 2 — Code + happy-path UAT(s)

Follow the project's normal practices. The **non-negotiable** parts:

- Every behavioural change must leave behind **executable evidence**.
  **Unit tests are prohibited** — they are not connected to the capability
  matrix and become stale silently as the matrix evolves. All tests must
  follow the `test_UAT_AC{N}_*` naming convention and be traceable to a
  capability matrix AC. A test that cannot be linked to an AC is not evidence.
  Read `EXTREME-GENERATIVE-DEVELOPMENT.md` (loaded automatically into every
  primed session — also at
  `xgd_source/core/workflow_v2/priming_docs/EXTREME-GENERATIVE-DEVELOPMENT.md`
  if you need to scan it directly) — the rules there govern what counts:
  - Real entry points (CLI, API, scheduler — never an internal callable).
  - No mocks of any system you own. Mock only true external boundaries.
  - Strong observations: assert on artifacts that could only exist if the
    behaviour actually happened. Exit codes alone are weak evidence.
- New tests live in `tests/` — never in `xgd_source/`.
- Code edits stay surgical: don't refactor surrounding code unless the user
  asked.

### Naming: the `FC_<TICKET-ID>_<slug>` convention

You are writing UATs **before** the capability matrix has acceptance criteria
for the new behaviour — reconciliation creates those later. Use a temporary,
deliberately-distinct name:

```
test_UAT_FC_<TICKET-ID>_<slug>
```

Example for a fix on `REQ-413`:

```python
# tests/cli/test_UAT_FC_REQ-413_log_command_selection.py

def test_UAT_FC_REQ_413_session_log_selected_by_recorded_command(workspace):
    """Happy path: `xgd log <execution>` selects the session log whose
    recorded command matches the execution, not the largest file."""
    # ... real setup, real `xgd log` invocation, strong assertion on output
```

The `FC_<TICKET-ID>_` prefix is a **semantic flag** — not a stylistic choice.
It tells reconciliation: "this is durable evidence for ticket X, but no AC
exists yet to attach it to." Reconciliation will, when it creates ACs, rename
the file/test to `test_UAT_AC<N>_<slug>` and update any references. **You do
not need to invent AC numbers** — that's reconciliation's job.

Scope: cover the **happy path** for the new behaviour. Edge-case ACs and
their UATs are reconciliation's responsibility once the matrix understands
the change. Don't try to anticipate every AC reconciliation will create.

### Quick regression scope

The smallest pytest scope that proves you didn't break adjacent behaviour:

```bash
# Scope: the directly-touched test file, plus any composition/static
# guardrail tests for the area you changed
.venv-working/bin/python -m pytest tests/<scope> -q
```

For workflow / FSM changes, **always** include
`tests/composition/test_*_static_guardrails.py` for the relevant family, plus
`tests/e2e/workflows/test_*_e2e.py` if the area has them.

If a test fails, fix the code (or fix the test if the test was wrong) before
proceeding. **Do not commit with failing tests.**

---

## Step 3 — Commit

### Bump the project version FIRST

Before the commit, run the bump script:

```bash
./bin/project/xgd_version_bump          # default: patch bump (X.Y.Z → X.Y.Z+1)
```

This edits `xgd_source/__init__.py` in place and prints `old → new`. Stage
that change with the rest of your commit. Patch bump is the right choice for
almost every free-coded cycle.

Use `--minor` or `--major` only when the user explicitly directs you to —
they're release-shape decisions, not routine bumps:

```bash
./bin/project/xgd_version_bump --minor  # X.Y.Z → X.Y+1.0  (resets patch)
./bin/project/xgd_version_bump --major  # X.Y.Z → X+1.0.0  (resets minor + patch)
```

Why bump on every cycle: `pip install` is a no-op when the version string
matches what's already installed, so a forgotten bump means your changes
don't propagate to anyone running the installed package. The script is one
line and removes any chance of forgetting.

### Commit message conventions

Single atomic commit per ticket where possible. If multiple commits are needed
(e.g. two distinct refactors that share a single intent), keep them small and
related; the SHAs you record on the ticket span all of them.

**Commit message conventions**:

- Subject ≤72 chars, imperative mood.
- End the subject with `[FREE-CODED]` so merge-back review can detect free-coded
  work that may collide with a later branch landing.
- No `Co-Authored-By: Claude …` trailer. Default for this repo is no LLM
  attribution.

Example:

```
fix(ticketing): index quality_fix_cycle so LATEST queries see the field [FREE-CODED]

The LATEST evaluator reads candidate fields from the index. Without
`quality_fix_cycle` in INDEXED_FIELDS the field came back None and broke
batch_quality_check exit_conditions silently.

Fix: add to INDEXED_FIELDS, bump INDEX_VERSION 2→3 to force a reindex.
```

Run a fresh `git status` after committing to confirm the tree is clean. Capture
the commit SHA(s):

```bash
git rev-parse HEAD                  # latest commit
git log --oneline main..HEAD        # all commits since main (multi-commit case)
```

---

## Step 4 — Update the ticket to free_coded

Move the ticket to `status=free_coded` and record the commit SHAs and a
`story_points` estimate. **`free_coded` is the stable resting state** — code
is committed, work is done, dispatcher does NOT auto-trigger reconcile from
here. Promotion to `ready_to_reconcile` (Step 5) is a separate operator
decision. The planner uses `story_points` to decide which free-coded tickets
to bundle together for co-reconciliation (REQ-236).

```bash
xgd ticket update <BUG-ID> --fields '{
  "status": "free_coded",
  "commits": ["<sha1>", "<sha2>"],
  "story_points": 2
}'
```

### Story points: scale of 1–20, default 2 (consistent with `intent_plan`)

This mirrors `intent_plan`'s convention exactly — the same scale, the same
default, the same "split anything bigger" rule:

- **1** — trivial / single-spot fix; one file, a few lines, no test infrastructure changes.
- **2** — default; small but multi-file, or a single area with a handful of test additions.
- **3–20** — larger cohesive changes; multiple touch points, broader test coverage, or a feature that spans several files but reconciles cleanly as a single unit.
- **>20** — STOP. Don't free-code it. Split into multiple tickets (each ≤20 points) with clear scopes, file separate tickets, and free-code each independently. The reconciliation pipeline assumes per-ticket cohesion; anything over 20 points is a develop ticket in disguise.

The estimate is non-binding for execution but lets the dispatch planner respect
the bundle size cap (default 20 points). If you omit `story_points`, the
planner assumes 1 — fine for genuine one-line fixes, lossy for anything
larger. Estimate honestly; the size cap is a soft guideline so being a bit
optimistic isn't catastrophic, but consistent under-estimation defeats the
purpose.

If there is exactly one commit, `commits` is still a single-element list:
`["<sha>"]`. Empty list (`[]`) is invalid for triggering reconciliation — the
dispatcher gates on `len(fields.commits) > 0`.

### Pre-handoff ticket sync

Before reporting "done" to the user, verify that the ticket body accurately
describes the implementation as it now stands. Read the ticket; read the diff;
check they tell the same story.

**Respect a title the user has set; add one if it is missing.** If the ticket
already has a meaningful title, that title belongs to the user — do not overwrite
it, even to "align" it with the work done. If the title is absent, empty, or a
placeholder like `(new ticket)`, set an appropriate one. When in doubt whether the
user set it, leave it alone and ask.

**Before replacing the body, read what is already there.** The user may have added
content — context, constraints, notes — between sessions. Merge your updates around
that content; do not silently overwrite it. If existing content conflicts with what
you were about to write, ask the user which version to keep.

This matters because the user may promote to `ready_to_reconcile` immediately
after this session ends. Once the dispatcher picks it up, reconcile treats the
ticket as authoritative — there is no further opportunity to correct it without
manual intervention.

If the iterative cycle reshaped the requirements (user reviewed the result,
found issues, you revised the approach), update the ticket body to reflect
the final design before handing back:

```bash
xgd ticket update <TICKET-ID> --body-file - <<'EOF'
## What changed

(precise description of the converged behaviour — what a user sees or experiences)

## Design decisions made during iteration

(what alternatives were tried or considered; what shaped the final design)

## Test plan

(UAT coverage for the final state — updated if iteration changed the scope)
EOF
```

`free_coded` is a stable resting state — nothing auto-fires. The promotion
to `ready_to_reconcile` (Step 5) is the explicit authorisation, giving you
a real operator-in-the-loop window. Park tickets at `free_coded` for as
long as you like.

---

## Iteration after operator validation

It is normal practice for the operator to keep a ticket at `free_coded` while
they validate the fix works correctly in practice — exercising the system,
running real-world scenarios, or reviewing the behaviour in context. If
validation reveals a gap or refinement, the standard workflow is to **return
to the same session and extend the existing ticket**, not open a new one.

**Why one ticket per intent**: Reconciliation treats `fields.commits` as the
complete list of commits for one unit of intent. Splitting related commits
across tickets forces the reconciler to reason about two overlapping intents,
complicating capability-matrix updates and increasing conflict risk.

### When this applies

| Ticket status | Action |
|---|---|
| `draft` or `in_progress` | Add commits freely — work is still in progress |
| `free_coded` | Add the new commit(s) to `fields.commits`; update the ticket body to describe the refined intent |
| `ready_to_reconcile` | **Check with the operator first** — the dispatcher may pick up the ticket at any moment. Clarify whether to hold promotion, or open a follow-up ticket for the additional change |
| Any other status | Not applicable — ticket is in or past the reconcile pipeline |

### How to add a commit to an existing free_coded ticket

1. Make the change and run the regression scope (Step 2 — same as always)
2. Bump the version and commit with `[FREE-CODED]` (Step 3 — same as always)
3. Append the new SHA to `fields.commits` and refresh the ticket body:

```bash
# Read the current commits list first
xgd ticket get <TICKET-ID>

# Append the new SHA
xgd ticket update <TICKET-ID> --fields '{
  "commits": ["<original-sha>", "<new-sha>"],
  "story_points": 3
}'

# Update body to reflect the refined understanding
xgd ticket update <TICKET-ID> --body-file - <<'EOF'
## What changed

(Complete description including the validation-driven refinement — not just the delta)

## Design decisions

(What the validation revealed and how it shaped the additional change)

## Test plan

(UAT coverage for both the original fix and the refinement)
EOF
```

The ticket status stays at `free_coded` — no transition is needed until you
are ready for reconcile.

---

## Step 5 — Operator promotes to ready_to_reconcile (dispatcher runs reconcile)

**This step is performed by the operator, not Claude.** Claude's work ends at
Step 4 (`free_coded`). The operator decides when to trigger reconciliation.

When the operator is ready, they promote the ticket:

```bash
xgd ticket update <BUG-ID> --fields '{"status": "ready_to_reconcile"}'
```

The dispatcher polls and, when it sees a ticket with
`status=ready_to_reconcile AND len(fields.commits)>0`, it runs:

```bash
xgd reconcile commits <sha1> <sha2> ...
```

This:

1. Validates each SHA is a non-merge commit reachable from HEAD.
2. Creates a fresh `reconcile-<8hex>` branch + worktree.
3. Runs the planner, story cycle, and review against the commit evidence.
4. Updates stories / ACs / UATs in the matrix to match what the code now does.
   **Reconciliation is responsible for finding every `test_UAT_FC_<TICKET-ID>_*`
   test in the input commits and either renaming it to `test_UAT_AC<N>_<slug>`
   (linking to a newly-created or existing AC) or deleting it (when redundant
   with a different UAT that better matches the AC).**
5. Auto-merges the reconcile branch back to main (`auto_merge_back` container
   semantics — same as `xgd develop`).
6. Transitions the original ticket: `ready_to_reconcile → reconciling →
   free_and_reconciled` and cleans up the reconcile branch + worktree.

### The FC orphan invariant

After reconciliation completes successfully, **zero** `test_UAT_FC_<TICKET-ID>_*`
files may remain on disk for any ticket that was reconciled in this run. The
workflow has a hard gate (Phase 2) that enforces this:

- A `check_fc_orphans` Python action runs after `reconciliation_review`
  passes. It scans the input commits' diffs for `test_UAT_FC_*` files and
  checks each is either renamed (the AC variant exists at the same path) or
  deleted.
- If any orphans remain, the FSM does **not** route to `terminal_failure`.
  It loops back to `reconciliation_review_prompt` with `fc_orphan_files`
  populated in the context. The review prompt sees the list and renames or
  deletes each one, then re-runs review verification.
- The loop has a max-iteration cap; if Claude can't close the loop within
  the cap, the workflow does eventually terminate `@fail`, leaving the
  branch + worktree preserved for human inspection.

Manual invocation of `xgd reconcile commits` works the same way (run from
the worktree containing your committed code, not from a fresh checkout).

If reconcile fails partway, the reconcile branch and worktree are preserved
for debugging. `xgd tag list reconcile` shows progress. To reset and allow
the dispatcher to retry from scratch:

```bash
xgd revert reconcile BUNDLE-82 --hard
```

Replace `BUNDLE-82` with the actual ticket ID (human-readable ID or UID).
`--hard` deletes all reconcile tags for that ticket, removes the
`reconcile-BUNDLE-82` worktree and branch, and archives any anchor reports.
After this the ticket is back at `ready_to_reconcile` and the dispatcher
will pick it up on the next poll cycle.

---

## What happens if you skip the ticket?

**Do not skip the ticket.** This is not a rule of thumb — it is a hard requirement.

Code committed without a ticket is detected and automatically reverted on the next sync.
No warning is issued. The work is lost.

The discipline of writing the scope first is also a sanity check: if you cannot write
one sentence describing what this change does and why, the change is not ready to be coded.

---

## Common mistakes

- **Creating the ticket at `status=ready_to_implement`.** That status is
  the dispatcher's develop trigger — within seconds the dispatcher spawns
  `xgd develop` against your ticket and starts a develop cycle, racing
  the free-coded change you're about to commit. Always create at `draft`.
  See "Status flow" in Step 1.
- **Forgetting `[FREE-CODED]` on the commit message.** Merge-back review then
  treats the commit as ordinary develop output and may accidentally overwrite
  it during a later branch landing.
- **Marking `status=free_coded` before tests pass.** The reconciler will find
  failing UATs and the workflow will terminal-fail.
- **Putting commits from a different branch in `fields.commits`.** The
  validator rejects SHAs not reachable from HEAD; the dispatcher would run
  `xgd reconcile commits` from main and reject them.
- **Editing ticket `.md` files directly.** Always go through `xgd ticket update`.
- **Prefixing ticket titles with "BUG:", "REQ:", etc.** The ticket type is already
  shown in the list. Use an area prefix instead: `Dashboard: …`, `FSM scheduler: …`,
  `resync workflow: …`.
- **Creating a scope ticket for prompt, configuration, document, or workflow YAML
  changes.** These artifacts have no tests and sit outside the capability matrix —
  they do not need reconciliation. Commit them directly without a ticket.
- **Creating a new ticket when the user says "also fix that", "can you also", or
  similar.** These phrases mean "extend the current intent", not "start a new one".
  When a ticket is already active in the session, add the new commits to it and
  update the body. Only create a new ticket if the user explicitly says so
  (e.g. "file a separate ticket for this", "open a new bug for that").
- **Multiple unrelated changes in one ticket.** Reconcile produces one plan
  per anchor; mixing concerns muddles the plan. Split the ticket.
- **Handing back to the user with a stale ticket body after an iterative
  cycle.** If the implementation evolved through user review and revision, the
  ticket body may still describe the original scope. The user may promote to
  `ready_to_reconcile` immediately — reconcile will then enforce the stale spec
  and can silently undo design decisions made during iteration. Sync the ticket
  before every handoff.

---

## What's NOT free coding

- Any change requiring a technical design document → `xgd develop`.
- Any change that crosses sprint boundaries → `xgd develop`.
- Anything where you don't yet know the right approach → write a `request`,
  let `xgd develop` do design first.
- Disposable shell scripts in `bin/` that aren't shipped → no ticket required;
  no reconcile.
