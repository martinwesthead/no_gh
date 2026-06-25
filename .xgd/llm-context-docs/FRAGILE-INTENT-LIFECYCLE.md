# Fragile-intent lifecycle and the working/main contract

**Audience**: contributors maintaining the working/main topology, the reconcile/develop/regression pipelines, and the merge drivers. This document is the conceptual model that explains *why* those pieces are the shape they are.

For the operator-facing process, see [`FREE-CODING.md`](FREE-CODING.md). For the implementation of the reconcile-from-main change, see [`RECONCILE-FROM-MAIN-DESIGN.md`](RECONCILE-FROM-MAIN-DESIGN.md).

---

## 1. The challenge: free-coded intents are fragile

The system is structurally equivalent to a biological immune system. The mapping is exact, not loose:

| Immune system concept | XGD equivalent |
|---|---|
| Definition of *self* | The capability matrix (capabilities, stories, acceptance criteria) |
| Surveillance mechanism | Regression runs and `test_fix` loops |
| Response mechanism (rejection of non-self) | Reset / rollback / revert during `test_fix` |
| Adaptation pathway (incorporation of new self) | Reconciliation — folds new code into the matrix so it becomes self |

Code that the matrix describes is *self* — protected. Code the matrix doesn't describe is *non-self* — to the surveillance machinery, it looks like a defect to be eliminated. This isn't a design accident; it's how the system maintains correctness as it grows. Tests under `tests/uat/**` are the matrix's executable form, and the regression / `test_fix` machinery is built to delete code those tests don't justify.

Free-coded intents — small, code-first changes the operator (or Claude in a free-coding session) lands on `xgd-working` before the matrix has been updated to describe them — are by definition NOT yet in the matrix. Until reconciliation incorporates them, they are *non-self*: surveillance treats them as defects. They are **fragile** in the immunological sense: exposed to surveillance prematurely, they get eliminated by the very mechanism designed to keep the codebase faithful.

Reconciliation is the adaptation pathway. `xgd reconcile <intent>` cuts a branch from `main`, cherry-picks the intent's commits onto it, updates the matrix to describe them on that branch, runs `test_fix` (surveillance) against the now-matrix-faithful state, and merges back to `main`. After reconciliation the intent is *self* and surveillance leaves it alone.

Until reconciliation completes, free-coded code lives on `xgd-working` and **must not be exposed to anything that runs `test_fix`** — exposure means elimination.

---

## 2. The solution: branch topology and the cut-from invariant

```
                 main          (tested, reconciled, matrix-described — the truth)
                  ▲
                  │ merge-back (auto_merge_back / test_fix passes)
        ┌─────────┼──────────────────────┐
        │         │                      │
  reconcile-X  develop-Y         regression-Z
   (cuts from   (cuts from         (cuts from main —
    main; cherry  main after        runs antibodies
    -picks bundle sync_working_     against main's
    commits)     to_main)           tested truth)
                  ▲
                  │
            xgd-working    (operator's scratchpad — holds fragile free-coded
                  ▲          intents until the next bundle is reconciled)
                  │
                  │ dispatcher resync (no test_fix; cherry-picks from watermark)
                  │
                 main
```

### The invariant

> **Anything that runs `test_fix` MUST cut from `main` and MUST merge back to `main`.**

This is the immunological privilege boundary. Surveillance only fires against matrix-described code (self); the scratchpad where non-self lives is shielded from it. `xgd-working` is *immune-privileged tissue* — fragile by virtue of being host to non-self, kept off-limits to surveillance until adaptation has done its job.

This applies to **reconcile**, **develop**, **regression**, and **merge-back** equally. They all cut from main, run their fix loops there, and merge back to main.

### Why each branch cut from main works

- **Reconcile** cuts from main even though the free-coded code it's about to reconcile lives on xgd-working. That's deliberate: reconcile populates its branch by cherry-picking only the specific SHAs in `fields.commits`. The capability-matrix work happens in the same branch alongside the cherry-picked code, then merges back to main as a single coherent unit. The fragile code is matrix-faithful by the time `test_fix` runs.
- **Develop** cuts from main after `sync_working_to_main` overlays xgd-working's tracked `.xgd/` tree onto main as one commit. The develop branch sees the operator's current ticket store but none of xgd-working's code commits. Develop builds new code AND updates the matrix in lockstep on its branch, then merges back. It never reaches into xgd-working's free-coded code; it builds an unrelated intent against a clean baseline.
- **Regression** cuts from main and runs the antibodies against main's tested truth. Cutting from xgd-working would expose un-described free-coded code to antibodies that would tear it down — the explicit failure mode this whole topology is built to prevent. (See the `regression cut-point gap` in §6.)

### Why merge-back targets main

`merge-back` is the operation that runs `auto_merge_back` (which itself runs an inner `test_fix` cycle on the merge result). Targeting main works because main is matrix-described. Targeting xgd-working would expose un-described free-coded code to `test_fix` — same disaster.

`xgd merge-back` from any worktree has to find or create a main checkout to do its work. As of `185f49a94f6` it spins up a temporary main worktree on demand (see §5).

---

## 3. The matrix as record of intent

§1–2 describe the matrix as the *definition of self* — what surveillance enforces against. There is a second, equally load-bearing role: the matrix is the system's *authoritative record of operator intent over time*. Reconciliation, merge-back, and any other workflow that touches matrix files needs to honour that record. Several principles follow.

### 3.1 The intent timeline

Every intent contributes a single point to a timeline. Position is determined by **when the intent is enacted on `xgd-working`**, not when the ticket was created or when its matrix entry happens to land on main.

- **Free-coded intents**: position is the timestamp of the *last* commit in `fields.commits`. The intent isn't fully on the timeline until all its commits have landed on xgd-working.
- **Developed intents**: position is when the develop's merged code propagates to xgd-working via resync.
- **Pre-commit tickets**: not on the timeline at all. A ticket created in February with no commit is a proposal, not yet an intent in the supersession-meaningful sense.

This is the only timeline that governs supersession. When two intents make conflicting claims on the same matrix surface, the one whose position is later wins, regardless of which one happened to merge to main first. The ordering of merge-backs into main is a consequence of dispatcher processing, not a record of operator intent — and we explicitly do not use it to adjudicate which intent supersedes which.

The reason this matters: reconciles run in parallel, completion is unpredictable, and the dispatcher's processing order can reverse the order in which the operator declared intents. If the matrix's authority were merge-back order, an older intent reconciled second would silently overwrite a newer intent reconciled first. Anchoring authority to working-side commit order keeps the matrix faithful to operator intent under realistic dispatcher behaviour.

### 3.2 Matrix entries are resilient by default

A matrix entry, once established, persists through implementation drift. `test_fix` is the enforcement: when implementation diverges from a matrix-pinned contract, the test fails and the implementation is brought back into compliance — *the matrix entry is not adjusted to match the drifted implementation*.

A matrix entry is mutated only when a later-position intent supersedes it. Two flavours:

- **Implicit supersession**: the new intent's body declares contradicting behaviour at the same surface. The new intent's intent-timeline position is later than the existing entry's owning intent, so the new intent wins. The reconciliation prompt updates the matrix entry to reflect the new intent. This is the common case.
- **Explicit supersession** (e.g., BUG-246 superseding BUG-222): the new intent's body names the prior ACs being invalidated. Used when the override needs to be loud — operator-Claude miscommunication, contested decisions, etc. Reconciliation prompts treat the named ACs as deliberately obsolete. This is exceptional.

The distinction between **implementation conflict** and **intent conflict** matters:

- *Implementation conflict*: intent Y unintentionally breaks intent X's behaviour. Y's intent has no quarrel with X. The matrix wins via test_fix — Y's implementation is iterated until X's UAT passes again. X is preserved without operator intervention.
- *Intent conflict*: intent Y deliberately changes intent X's behaviour. Y's body says so. The matrix is updated to reflect Y. X's AC is invalidated.

The default is implementation-conflict. test_fix's resilience handles it. Intent-conflict is the explicit-declaration path.

### 3.3 The matrix follows intent, not implementation

The matrix is constructed by reconciliation from a chain of authority:

1. **The intent ticket body** (primary) — the operator's deliberate spec.
2. **Captured Claude dialogue, attached to the ticket as a comment** (secondary) — clarifies and fills out the body. Loses to the body when they disagree.
3. **The implementation itself** (tertiary) — fills remaining gaps. Hint about what the operator was trying to do; loses to body and dialogue when any disagree.

Higher-priority sources win conflicts. The implementation is a hint, not the truth. If an operator's free-coded commit accidentally implements pink instead of the intended red, the matrix pins **red** — and test_fix surfaces the implementation bug as a UAT failure for fix.

This trade-off is deliberate. Letting implementation override intent would make operator typos and brain-farts silently authoritative; the alternative is occasional operator-surprise when the matrix corrects an error back to the spec, but that surprise is recoverable (file a corrective intent) and signals the original spec needed updating. Catching regressions and bugs in free-coded implementations wins over avoiding surprise.

The matrix pins **user behaviour** at the surface the intent declares. Implementation-detail choices below that surface (library, component, internal algorithm) stay in the ticket body as guidance and do **not** become matrix entries — even when testable. Pinning them would prevent legitimate evolution; the matrix is interface, not implementation.

(Multi-surface specification — internal APIs, architectural rules, plugin contracts as matrix entries — is a deliberate gap in the current model. See §6.)

In principle the matrix is reconstructible by replaying the intent ledger in chronological order, since every entry has an owning intent and a supersession rule — but full reconstruction would be laborious in practice. The operationally useful consequence is narrower: **when the matrix state is uncertain or disputed** — a structural_validation finding conflicts with an AC's body, a reconcile prompt is unsure which version of a behaviour is current, a merge produces ambiguity — reading the relevant intents in chronological order is the correct resolution path. The ordered intent ledger is the everyday arbiter of uncertainty, not just a theoretical recovery mechanism.

### 3.4 Three workflow categories and their matrix-mutation rights

Workflows that touch the codebase fall into three categories, with distinct contracts:

| Category | Examples | May mutate code on main | May mutate matrix on main | Constraint |
|---|---|---|---|---|
| **Intent-bearing** | `reconcile`, `develop` running for a specific intent ticket | Yes (the intent's commits) | Yes (at intent's declared surface) | Subject to intent-timeline ordering against existing entries; cannot supersede a matrix entry whose owning intent has a later T1/T5 position |
| **Structural maintenance** | `structural_validation` | No | Yes (reorganisation only) | MUST preserve the semantic content of every existing AC. May restructure, rebalance, fill gaps in the matrix's *organisation*; may NOT change *what is specified* |
| **Drift recovery** | `fix_sync_main_review`, `strict_advance_gate`'s auto-fix loop, `sync_main` fix prompts | No | No | No intent ticket; no T1/T5 position; cannot author code or matrix mutations on main. Run test_fix; defer to its verdict; escalate cleanly when test_fix flags genuine issues |

The third category is the load-bearing constraint. Drift-recovery workflows are tactical responses to gates / observations — they have no intent ticket they're running *for*, no operator articulation of what they intend to specify, no position on the intent timeline. They observe; they do not resolve. When a drift-recovery workflow notices code or matrix divergence, the only legitimate action is to surface the divergence for an intent-bearing process to address — never to author its own resolution against main.

### 3.5b The sequential bundle model (REQ-483 / REQ-491)

The original model permitted parallel streams of reconciliation, with bundles drawn from arbitrary points on the intent timeline and orphan code commits swept separately by a dedicated orphan process. **That model was abandoned** after observing two unrecoverable failure modes:

1. **Temporal-dependency loss under out-of-order reconcile.** Free-coded implementations frequently depend on each other across intents. Cherry-picking commits out of sequence (e.g. dispatching a later intent before an earlier one) produces gaps that the cherry-pick step cannot reasonably regenerate — and even if it succeeds, the gaps still need to be merged with the original implementations they were substituting for, producing a second class of merge conflicts.

2. **Interleaving.** Intent I₁ has commits C₁ at t₁ and C₂ at t₂. Intent I₂ has commit C₃ at t₃ with **t₁ < t₃ < t₂**. C₃ depends on C₁ (it lands after C₁ on xgd-working); C₂ may depend on C₃. Processing I₁ and I₂ separately means choosing some order — `[C₁, C₂, C₃]` or `[C₃, C₁, C₂]` — that breaks at least one dependency. Intent atomicity (commits within an intent are non-divisible) combined with interleaving forces **co-bundling**: I₁ and I₂ must be reconciled together as one bundle that processes `[C₁, C₃, C₂]` in temporal order.

**The replacement model: sequential bundles.**

- Commits on xgd-working are reconciled **in temporal order, sequentially**, one bundle at a time. Bundle K must be fully reconciled before bundle K+1 begins.
- A bundle is a **maximal temporally-contiguous slab** of xgd-working commits. Slab `[B(K-1)l+1, BKl]` includes everything: owned free-coded commits, ticket auto-commits, workflow audit commits, and any orphan code commits that happen to fall in that range. The bundle is responsible for all of it.
- The planner builds bundles by walking xgd-working forward from the watermark (§4.7), accumulating intents under a size cap, and resolving interleaving by co-bundling overlapping intent ranges.
- After ff_push, the bundle's commits are on main as cherry-picked twins (re-authored SHAs). The bundle's status flips to `free_and_reconciled`. The watermark advances; the next bundle begins where this one ended.

There is no separate "orphan" path. Orphan code commits that the planner can't tie to an explicit intent are still folded into a bundle's temporal slab and ride along with the rest of the slab through reconcile.

### 3.5 The destructive failure mode this protects against

On 2026-05-03, BUNDLE-38's `auto_merge_back/cycle/0/sync_main` ran `strict_advance_gate`, which compared the post-sync state to a stale baseline (`e232a500`, predating REQ-448's merge to main). The gate reported "lines lost" — those lines were REQ-448's legitimate deletion. The FSM transitioned to `fix_sync_main_review`, a `claude_prompt` workflow, which authored `512c52e807e` reverting both REQ-448's implementation AND the UAT pinning REQ-448's intent.

By the time the auto-fix had landed, REQ-448 was `free_and_reconciled` but its intent had been silently destroyed on main. The matrix's resilience — which would have caught the implementation revert via REQ-448's UAT failure — could not save the intent because the same auto-fix that reverted the implementation also reverted the UAT, leaving an internally consistent old state that test_fix could not flag.

`fix_sync_main_review` is in category three above. Under the contract, it had no authority to author either mutation. With the constraint applied, the workflow would have observed the gate's "lines lost" report, run test_fix against the post-sync_main state (which carries REQ-448's UAT intact), seen test_fix pass, and exited with no edits. REQ-448 would have survived.

---

## 4. The processes that maintain the topology

The processes split into **two layers** — same project, different roles:

- **Immune processes** (subset): strict enforcement of self vs non-self. They run `test_fix`, and they reject changes that don't make the codebase matrix-faithful. The cut-from-main invariant exists to keep them safe — they MUST run against matrix-described code or they'll eliminate everything fragile in their path.
  - **Reconcile** — adaptation pathway: incorporates a new intent into self by updating the matrix and proving correctness via `test_fix`.
  - **Develop** — adaptation pathway: synthesises a new intent and adds it to self (matrix + code together).
  - **Regression** — pure surveillance: runs `test_fix` against main's tested truth to detect drift.
  - **merge-back** — gatekeeper: refuses to land non-matrix-faithful changes on main (the inner `auto_merge_back` cycle runs `test_fix`).

- **Maintenance processes**: broad maintenance, state movement, and resync. They never run `test_fix`. They keep the operating environment healthy without ever being arbiters of self vs non-self.
  - **Dispatcher resync** — replaces xgd-working's pre-watermark history with main and cherry-picks unreconciled free-coded commits onto the new base. Triggered by the dispatcher immediately after every reconcile, and as a standalone step whenever main advances without a pending reconcile. Runs as a subprocess outside the workflow YAML engine (`xgd_source/core/dispatcher/resync.py`).
  - **`sync_working_to_main`** — overlays the operator's ticket store onto main at workflow start. Watermark-scoped since REQ-495: only `.xgd/` paths changed after the fully-reconciled prefix are staged.

The two layers cooperate: maintenance processes move code and matrix state around to keep the geometry tight; immune processes decide what counts as self. Maintenance processes must never act as ad-hoc immune processes — they don't run `test_fix`, they don't try to validate, they don't reject. They just plumb. That separation is what lets fragile work survive on `xgd-working` while the system as a whole stays faithful.

### 4.1 Reconcile (`xgd reconcile <intent>`)

Cuts a fresh branch from main, cherry-picks the commits in the bundle's window onto it, runs the reconcile FSM, runs `test_fix`, merges back to main.

- **Whole-bundle-or-nothing on cherry-pick conflict**: if any commit in the bundle conflicts when cherry-picked onto main, the whole branch is torn down and a `CherryPickConflict` is raised. Operators don't compose bundles by hand — the dispatcher planner does — so a conflict means the planner needs to re-plan with the missing dependency included.
- **Window is bounded below by the fully-reconciled prefix watermark** (REQ-491) — see §4.7 for the algorithm. The lower bound is NOT `main` because cherry-picks re-author SHAs on the way to main, so SHA-reachability (`main..xgd-working`) silently re-walks every prior reconciled bundle.
- Implementation: `xgd_source/core/cherry_pick.py`, workflow `cherry_pick_bundle.yaml`.

### 4.2 Develop (`xgd develop <intent>`)

Cuts a fresh branch from main after running `sync_working_to_main`. Runs the full develop pipeline (technical design → sprints → quality cycles → review). Merges back to main.

- `sync_working_to_main` runs a watermark-scoped overlay: only `.xgd/` paths changed after the fully-reconciled prefix watermark are staged onto main as one commit. The develop branch starts with the operator's latest ticket / config state but none of xgd-working's code commits.
- Implementation: `xgd_source/core/sync.py`, workflow `sync_working_to_main.yaml`; develop entrypoint `xgd_source/xgd.py:cmd_develop`.

### 4.3 Regression (`xgd regression`)

Runs the antibodies against the codebase. **Should** cut from main; today it cuts from `self._workspace` HEAD (which, when invoked from xgd-working, IS xgd-working). This is a known gap — see §6.

- Implementation: `xgd_source/core/regression/lifecycle.py:179`.

### 4.4 Merge-back (`xgd merge-back <branch>`)

Drives `auto_merge_back` to merge `<branch>` into main. Always targets main.

- Runnable from any worktree (commit `185f49a94f6`): when not on main, `cmd_merge_back` spins up a temp main worktree under `.xgd/tmp/merge-back-main-<8hex>`, runs the merge there, and tears down on exit (success, exception, or `sys.exit`). Operator stays on xgd-working.
- Implementation: `xgd_source/cli/cmd_merge_back.py`.

### 4.5 Resync (dispatcher-managed, REQ-492/REQ-509)

Keeps xgd-working aligned with main by rebasing the unreconciled tail onto main's latest tip. **Runs no `test_fix`.**

The rebase window is bounded by two watermarks stored in `.xgd/tmp/resync_state.json`:

- **WM2** (`wm2_highest_reconciled_working_sha`) — the **scope signal**. Written by `merge_back/success.py` when a reconcile completes; records the xgd-working commit at the top of the just-landed bundle. Resync replays only `WM2..xgd-working` — commits after the highest point already reconciled onto main. Falls back to `compute_reconciled_watermark` (§4.7) when WM2 is absent (pre-REQ-542 state files, fresh repos).
- **WM1** (`wm1_last_resynced_main_sha`) — the **trigger signal**. Written by resync on successful completion; records the main SHA xgd-working was last aligned to. The dispatcher fires resync when `current_main_sha != WM1`.

**`.xgd/`-only commit exclusion.** Commits that touch only `.xgd/` paths are excluded from the rebase window (via `:(exclude).xgd` pathspec). They reach main via `sync_working_to_main`'s squash; re-applying them would produce empty or conflicting commits.

**Core algorithm (REQ-509 — rebase replaces per-commit cherry-pick loop):**

1. Resolve WM2 (from state file, or fallback to `compute_reconciled_watermark`). Enumerate post-WM2 commits on xgd-working, excluding `.xgd/`-only commits.
2. Cut a resync worktree at xgd-working's current tip.
3. Run `git rebase --empty=drop --onto main <WM2>` inside the worktree. `--empty=drop` silently discards any commit whose patch-id matches a commit already on main.
4. On conflict pause: run mechanical pre-filters first (archive-deleted files, add+add take-HEAD). If unresolved conflicts remain, invoke the `resolve_conflicts` LLM workflow — one LLM session loops `git rebase --continue` until the rebase completes or hits an irresolvable conflict. (One session handles the whole sequence, not one session per conflict as in the old cherry-pick model.)
5. **Dirty-workspace gate**: before publishing, wait for the operator's working-tree to be clean (30-minute timeout).
6. **CAS publish**: `git update-ref refs/heads/xgd-working <new-tip> <expected-old-sha>`. Fails cleanly if the operator committed during the publish window; dispatcher retries next cycle.
7. **SHA remap**: rebase re-authors all post-WM2 commits. Resync rewrites `fields.commits` on every open intent ticket whose stored SHAs fall in the rebase window, using patch-id alignment with `[FREE-CODED]` subject fallback. Files a `resync_remap` report ticket for audit.
8. **Write WM1**: `write_resync_state(wm1=current_main_sha)` — signals the dispatcher that working is aligned with this main SHA.

**Dispatcher integration:**
- **Trigger**: `_maybe_spawn_resync` fires when `current_main_sha != WM1` (reads WM1 from `resync_state.json`). Does not fire when a live reconcile is detected (in-flight check via `.xgd/workflow.lock` files).
- **After every reconcile**: `merge_back/success.py` writes WM2 and advances main. Next poll: `main != WM1` → resync fires from new WM2 onto new main.
- **Standalone main advance** (develop/regression merge-back): main advances, WM2 and WM1 unchanged. Next poll: resync fires, replays the same WM2 window onto the new main tip.
- **Reconcile can run while resync is in-flight** (BUG-421 dropped the reverse mutex). Resync does not fire while a reconcile is in-flight.

**Implementation:** `xgd_source/core/dispatcher/resync.py:run_resync()`. Spawned by the dispatcher as `xgd resync run` subprocess — not via the workflow YAML engine.

### 4.6 What lives where

| State | Lives on | Reaches main via |
|---|---|---|
| Tickets / matrix entries (`.xgd/tickets/**`, `.xgd/config.yaml`) | xgd-working (operator/Claude edits) | `sync_working_to_main` overlay (at workflow start) and per-ticket touches in reconcile/develop merges |
| Free-coded code (the fragile thing) | xgd-working | reconcile (bundle cherry-pick) |
| Reconciled / developed code | reconcile-X / develop-Y → main | merge-back |
| Antibody verdicts / regression artifacts | regression-Z → main | merge-back |

### 4.7 The reconciled-prefix watermark (REQ-491/REQ-542)

**Primary source (REQ-542)**: `merge_back/success.py` writes WM2 (`wm2_highest_reconciled_working_sha`) to `resync_state.json` after each reconcile completes. Resync reads WM2 directly — no ticket-store walk needed for the common case. This is the scope signal described in §4.5.

**Fallback**: `compute_reconciled_watermark` (described below) is called when WM2 is absent: pre-REQ-542 state files, fresh repos, or the rare edge case where the WM2 write failed. The rest of this section documents the fallback algorithm.

---

Reconcile's cherry-pick window has to be bounded below by "the latest xgd-working SHA whose content is already on main." This is NOT the same as `git merge-base main xgd-working`, because cherry-picks **re-author SHAs** (the original `c76ac79e` becomes some new SHA on main with the same content), so SHA-reachability cannot see the equivalence. Naïvely walking `main..xgd-working` re-walks every prior reconciled bundle on every subsequent reconcile.

Patch-id equivalence (`git cherry`) doesn't fix this either. `sync_working_to_main` brings the ticket tree to main as a single squash; per-commit cherry-picks of ticket auto-commits already in that squash become **empty commits** on main with no patch and thus an empty patch-id, which never matches the original's non-empty patch-id. Roughly 87% of BUNDLE-65's window was in this state — patch-id said "new" when the content was already on main.

**The watermark is computed from the bundle chain in the ticket store.** The ticket store is the only place that records bundle boundaries explicitly and is already used by the dispatcher for unrelated decisions, so reusing it adds no new state.

**Algorithm.** Walk xgd-working forward from `merge_base(main, xgd-working)` and advance a cursor under two rules:

| Commit shape | Rule |
|---|---|
| Owned by a bundle/intent (SHA in `fields.commits`) | Advance iff owner's `status == "free_and_reconciled"`. Owned-but-unreconciled stops the walk. |
| Co-traveler (no owning bundle) | Advance iff its committer timestamp ≤ `reconciled_ceiling` (the latest committer timestamp across all SHAs owned by any free_and_reconciled bundle/intent). Co-travelers beyond the ceiling are new growth that has not yet been claimed by a reconciled bundle, and must be carried in the next reconcile's window. |

Return the last advanced SHA. Fall back to the merge-base when no reconciled bundles exist (inaugural reconcile).

**Abandoned-ticket commits (REQ-498).** Commits owned by tickets with status `abandoned`, `wont_fix`, or `deprecated` are treated as co-travelers for watermark purposes — advance iff `ts ≤ reconciled_ceiling` — rather than as definitively on main. The planner still excludes these tickets from bundle membership; their commits ride along in the enclosing bundle's temporal slab as unowned co-travelers and reach `main` through that bundle's reconcile.

**Why this is robust to out-of-order bugs.** Suppose bundle K is reconciled while bundle K-1 is still in flight. K-1's commits are still owned-by-unreconciled — the walk stops at K-1's first owned commit even though K (later in time) is reconciled. The watermark does NOT advance past the gap. A naïve "latest reconciled bundle's last commit" query would return K's last commit and silently skip K-1's range. The forward-walk catches the gap by construction.

**Failure modes detected:**

| Stop condition | Meaning |
|---|---|
| Commit owned by un-reconciled bundle/intent | In-flight reconcile, abandoned bundle, or out-of-order completion — the watermark stops at the last contiguous-reconciled commit |
| Co-traveler with ts > reconciled_ceiling | New growth past the latest reconciled commit — must be in the next reconcile's window |
| Walk reaches xgd-working's tip cleanly | Everything is reconciled and on main (the next reconcile's window collapses) |

**Failure mode the algorithm is conservative about.** If `finalise_merge_back`'s status flip fails after `ff_push` already succeeded, the bundle's content IS on main but its status still says `reconciling`. The watermark stays at the previous bundle's last commit — the next reconcile re-does some no-op cherry-picks but never skips work. The unsafe direction (status says reconciled but content isn't on main) is not constructible because the status flip runs AFTER ff_push.

- Implementation: `xgd_source/core/cherry_pick.py::compute_reconciled_watermark`.
- UATs: `tests/unit/cherry_pick/test_UAT_FC_REQ-491_watermark.py` (W1–W7b).

---

## 5. Recent XGD-specific git hacks

These are pragmatic plumbing fixes the topology surfaces but git doesn't natively handle. They're project-specific because they encode the working/main contract, not generic git workflow concepts.

### 5.1 Custom merge driver: `merge_version_max`

**Problem**: every code commit bumps `xgd_source/__init__.py`'s `__version__` field. Sequential cherry-picks of free-coded commits during reconcile conflict on the version line — pure noise, but blocks the rebase.

**Solution**: `.gitattributes` registers a custom merge driver for `xgd_source/__init__.py` that takes the maximum `__version__` across the conflict's three sides (ours, theirs, ancestor). Conflicts on OTHER content in that file still surface normally — the driver only auto-resolves the version-only case.

- Driver: `xgd_source/scripts/merge_version_max.py`.
- Tests: `tests/scripts/test_merge_version_max.py` (M1–M6, including a real-rebase end-to-end UAT).
- Per-clone setup: `git config merge.xgd-version-max.driver "./xgd_source/scripts/merge_version_max.py %O %A %B %P"` (a follow-up bootstrap step is pending).

### 5.2 Custom merge driver: `merge_ticket_recent`

**Problem**: ticket files at `.xgd/tickets/**/*.md` are concurrently edited from multiple sources. xgd-working has the operator's local edits; main has reconcile-driven edits that came back from feature-branch merges. When cherry-picking free-coded commits during resync, or when `sync_working_to_main` stages post-watermark ticket edits (REQ-495), ticket files can appear at different versions on both sides — a conflict that has no meaningful "take one side wholesale" answer.

**Solution**: `.gitattributes` registers a driver for `.xgd/tickets/**/*.md` that takes the side with the more recent `updated_at` field in YAML frontmatter. This mirrors the dashboard's existing semantic for unifying divergent ticket copies (most-recent edit wins). Falls through to standard conflict if neither side parses. `sync_working_to_main` applies this same semantic explicitly for post-watermark ticket divergence (REQ-495).

- Driver: `xgd_source/scripts/merge_ticket_recent.py`.
- Tests: `tests/scripts/test_merge_ticket_recent.py` (T1–T7b, including two real-rebase UATs).
- Commit: `9f466a8492c` (xgd-working) / `b456c0b9f6e` (main).

### 5.3 `.gitattributes` self-rule: `merge=ours`

**Problem** (historical): when an older rebase-based resync model was in use, the `.gitattributes` file add+add-conflicted with main's larger version as driver registrations accumulated. Git's add+add conflict path doesn't consult merge drivers, so the file ended up with conflict markers.

**Solution**: the file declares `.gitattributes merge=ours` against itself. On any conflict, the rebase target's version (main's, the strict superset of registered drivers) wins.

- Commit landing the self-rule on main: `7ed2ea79e95`.
- The original conflict class is no longer reproducible with the current cherry-pick resync. The self-rule remains in place as a harmless guard against any future conflict on `.gitattributes`.

### 5.4 `xgd merge-back` runnable from any worktree

**Problem**: pre-fix, `xgd merge-back` had a launch-time guard that refused with `Error: xgd merge-back must be run on main. Switch to the main worktree first.`. The operator works on xgd-working almost always, so this papercut hit every merge-back attempt.

**Solution**: launch guard removed. `cmd_merge_back` wraps its body in `_temp_main_worktree(operator_workspace)`. When the operator is already on main it's a no-op; otherwise the helper creates a temp worktree on main under `.xgd/tmp/merge-back-main-<8hex>`, runs the merge there, and tears down on exit (success, exception, or `sys.exit`). The operator's HEAD never leaves xgd-working.

- Implementation: `xgd_source/cli/cmd_merge_back.py:_temp_main_worktree`.
- Tests: `tests/cli/test_UAT_FC_merge_back_runs_from_any_worktree.py` (W1–W5).
- Commit: `185f49a94f6`.

### 5.5 The resync conflict model: rebase on the post-watermark window (REQ-492/REQ-509)

**Historical problem**: bare `git rebase main` directly on xgd-working failed structurally on every reconcile cycle. Reconcile cherry-picks commits onto a fresh-from-main branch, producing re-authored SHAs with the same content but different commit objects. When resync later tried to rebase xgd-working (which still has the original SHAs) onto main (which has the cherry-pick twins), git sees the same content arriving from two different directions and produces deterministic textual conflicts at every reconciled commit. No merge driver can resolve structural rebase conflicts.

**First solution (REQ-492)**: per-commit cherry-pick loop. The reconciled-prefix watermark (§4.7/REQ-491) gives an exact split point: everything before the watermark is already on main via cherry-picked twins; only post-watermark commits need to travel forward. Resync cut a fresh branch from main and cherry-picked only post-watermark commits — bypassing the conflict-prone reconciled range entirely.

**Second solution (REQ-509)**: replaced the per-commit cherry-pick loop with `git rebase --onto main <WM2>` inside a resync worktree. The scope is identical — only the post-watermark (post-WM2) window — but one rebase operation handles the entire sequence, with a single LLM `resolve_conflicts` session for all conflicts rather than one session per cherry-pick conflict. The key insight: rebasing is safe when scoped correctly to the post-watermark window; the conflict-prone reconciled commits are below WM2 and entirely outside the rebase scope.

Because the re-authored SHAs are written back to intent tickets immediately after publish (§4.5 SHA remap step), the watermark walk and the planner find the correct SHAs on the next poll cycle.

- Implementation: `xgd_source/core/dispatcher/resync.py:_rebase_loop`.
- Merge drivers (`merge_version_max`, `merge_ticket_recent`) remain relevant for cherry-pick conflicts during `cherry_pick_bundle` (reconcile's commit application), but are not the primary handler for resync conflicts — the LLM `resolve_conflicts` workflow handles those.

---

## 6. Known gaps

These violate the §2 invariant, the §3 matrix-mutation contract, or the §4 processes' contracts and are tracked for follow-up:

1. **Regression cuts from xgd-working.** `xgd_source/core/regression/lifecycle.py:179` runs `git rev-parse HEAD` against `self._workspace`, which is the operator's checkout (xgd-working). The branch must cut from `refs/heads/main` instead. Until fixed, regression-driven merge-backs carry whatever was on xgd-working at run time — including unreconciled fragile code — into main.

2. **Workflow engine `git add -A` auto-commit.** Workflows commit their bookkeeping at the end of each run via `git add -A`, which sweeps any unrelated tree state (including files written by background agents in the same worktree) into the workflow's commit. The dispatcher resync is not affected — it runs outside the workflow engine entirely and commits only the cherry-pick result. The gap affects any remaining workflow YAML that relies on `git add -A`. Fix: scope per-workflow commits to a known path set, not `-A`.

3. **Per-clone merge-driver registration.** The merge drivers are committed to the tree (`.gitattributes` + scripts) but the `.git/config` registration is per-clone and currently set up by hand. Fix: an `xgd setup` bootstrap step that registers the drivers on first run.

4. **Stranded-commit visibility.** Any code commit on xgd-working that the planner can't attach to an intent simply rides along in the next bundle's temporal slab. That's mostly fine, but the watermark algorithm (§4.7) does not distinguish "co-traveler is a ticket auto-commit (will sync via `sync_working_to_main`)" from "co-traveler is an unowned code change (only sync path is reconcile)." Both advance the watermark when ts ≤ ceiling. Operationally we want the same accept-then-reconcile behaviour, but a visibility surface (`xgd orphan list` or a dashboard widget) would make it actionable rather than silent.

5. **Drift-recovery workflows currently violate the §3.4 contract.** `fix_sync_main_review` and `strict_advance_gate`'s auto-fix loop today author code and matrix mutations on main without an intent ticket. The 2026-05-03 BUNDLE-38 / REQ-448 incident (§3.5) was a direct consequence. Fix: redesign these prompts to be matrix-first — run test_fix, defer to its verdict, restore lines only for unclaimed mutations, never modify UAT files. A defense-in-depth claim-check at merge-back time would also catch escapes (refuse to merge any code or matrix mutation not claimed by some ticket's `fields.commits`).

6. **Multi-surface specification.** The current matrix line is **user behaviour**. Internal APIs, architectural rules, plugin contracts — surfaces that are not user-visible in the conventional sense but where pinning a contract would prevent meaningful drift — are not currently expressible as matrix entries. This deferral is acceptable for projects where user behaviour is the only protected surface, but does not scale to library / framework / multi-component projects. The likely shape of the resolution: intent tickets explicitly declare their surface levels, and the matrix admits entries at any declared level. Outstanding design.

7. **Codependent-intent dispatcher ordering.** When two unbundled intents have a `blocked_by` relationship and the dispatcher must order them, today's selection (priority + updated_at) does not consult the intent timeline. Result: the dispatcher can reconcile an older intent after a newer one, producing T4 ordering that disagrees with T1 ordering. The matrix-resilience model (§3.2) handles this when reconciliation prompts check existing entries' owning-intent positions before mutating, but that check is not yet implemented in the prompts. Fix: reconciliation prompts must consult `T1`/`T5` of the intent owning any matrix entry they would mutate; refuse to supersede an entry whose owner has a later position.

---

## 7. Glossary

- **Self / non-self** — borrowed from immunology. *Self* is code described by the capability matrix (protected). *Non-self* is code the matrix doesn't describe (eliminated by surveillance unless reconciled).
- **Capability matrix** — the system's *definition of self* AND its *authoritative record of operator intent over time*. The structured spec under `.xgd/tickets/**` describing what the codebase is supposed to do. Capabilities, stories, acceptance criteria; the source of truth tests pin to.
- **Surveillance** — `test_fix` plus the regression loop. Detects drift between code and matrix; eliminates non-self.
- **Adaptation pathway** — reconciliation (and develop). Incorporates new code into self by updating the matrix to describe it, then proving correctness via surveillance.
- **Immune-privileged** — tissue / branch shielded from surveillance. `xgd-working` is the only immune-privileged branch in the system.
- **Free-coded intent** — a code-first change that lands on xgd-working before the matrix has been updated. Fragile (non-self) until reconciled.
- **Reconciliation** — the adaptation pathway for free-coded intents: cuts from main, cherry-picks the intent's commits, updates the matrix to describe them, runs surveillance, merges back to main. Makes the intent self.
- **`xgd-working`** — the operator's scratchpad branch. Immune-privileged. Holds fragile work-in-flight. Never exposed to `test_fix`.
- **`main`** — the tested, reconciled, matrix-described truth. The only branch `test_fix` runs against.
- **`sync_working_to_main`** — a watermark-scoped overlay: only `.xgd/` paths changed on xgd-working **after** the fully-reconciled prefix watermark are staged. For ticket files where both branches have diverged post-watermark, `merge_ticket_recent` semantics apply (newer `updated_at` wins). Published via CAS `git update-ref` on a temp branch cut from main. Used at workflow start to give develop / reconcile branches the operator's current matrix state. (REQ-495.)
- **Maintenance processes** — dispatcher resync and `sync_working_to_main`. Maintenance / plumbing — never run `test_fix`, never act as ad-hoc immune processes.
- **Immune processes** — reconcile, develop, regression, merge-back. Run `test_fix`. Cut from main, merge to main.
- **`fields.commits`** — the per-ticket SHA list claiming "these commits are this ticket's work". Reconcile cherry-picks them; the watermark walk uses them to attribute commits to their owning intents; the planner uses them to decide which intents fall within the next bundle's temporal window.
- **Intent timeline** — the timeline of when intents are enacted on xgd-working. Position is the timestamp of the *last* commit in `fields.commits` for free-coded intents, or the moment a develop's merged code propagates to xgd-working for developed intents. The only timeline that governs matrix supersession. See §3.1.
- **T1 / T5** — shorthand for an intent's intent-timeline position. *T1* is used for free-coded intents (last-commit-on-working timestamp); *T5* for developed intents (sync-to-working timestamp).
- **Implicit supersession** — a new intent's body declares contradicting behaviour at the same matrix surface; the new intent's later T1/T5 makes it authoritative; reconciliation updates the existing matrix entry. The common case.
- **Explicit supersession** — a new intent's body explicitly names the prior ACs being invalidated (e.g., "BUG-246 supersedes BUG-222: AC-3965, AC-3970 INVALIDATED"). Used when the override needs to be loud — operator-Claude miscommunication, contested decisions, etc. Exceptional.
- **Implementation conflict** — a new intent unintentionally breaks an existing intent's behaviour at the implementation level; the new intent's body has no quarrel with the existing one. Resolution: matrix-resilience preserves the existing matrix entry; test_fix iterates the new intent's implementation until the existing UAT passes again.
- **Intent conflict** — a new intent deliberately changes an existing intent's specified behaviour. Resolution: later T1/T5 wins; the matrix is updated to reflect the new intent.
- **Chain of authority** — the precedence reconciliation prompts use when deriving matrix entries: (1) intent ticket body, (2) Claude dialogue captured as ticket comment, (3) implementation. Higher-priority sources win conflicts. The implementation is a hint, not the truth. See §3.3.
- **Matrix-mutation contract** — the §3.4 rules constraining which workflows may mutate code / matrix on main. Three categories: intent-bearing (may mutate at intent's surface, subject to T1/T5 ordering); structural maintenance (may reorganise matrix structure but must preserve semantic content); drift recovery (may not mutate at all; observe and defer to test_fix).
