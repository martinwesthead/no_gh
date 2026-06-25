# XGD Philosophy

## Core Principle: Evidence of Correctness Over Code

> "XGD's primary value lies not in generating code, but in producing and maintaining **evidence of correctness** — clear, inspectable artifacts that demonstrate the software does what it claims to do and remains evolvable over time."

XGD is fundamentally **evidence-first**, not code-first. Code is a necessary artifact, but it is not sufficient. Every change made under XGD's control must leave behind durable evidence that explains **what the system does, why it does it, and how we know it works**.

This philosophy applies regardless of whether code is produced from a specification, through interactive exploration, or by fixing and refining existing implementations.

---

## Core Principle: Simplicity Over Preservation

> "The simplest solution that passes all tests is the correct solution. Complexity is debt. Preservation is not a virtue."

XGD operates under a strict simplicity mandate:

- **Fewer code paths** — One way to do something, not two
- **Fewer options** — Configuration over runtime mode detection
- **Fewer abstractions** — Direct implementation over premature generalization
- **Fewer lines** — Deletion is a feature, not a loss

Simplicity is not about writing less code initially. It is about **refusing to accumulate complexity over time**.

Every iteration should leave the codebase simpler or equally simple — never more complex for the sake of preservation.

---

## Core Principle: No Human in the Coding Loop

> "The system must self-resolve or die terminally. No escape hatch leads to a human reviewer."

XGD runs autonomously.  There is no human waiting to unblock a "needs review" state, no reviewer who will look at a flagged result and nudge the cycle forward.  Every time a workflow emits an outcome that assumes a human next-action, it is a silent dead-end — and in practice, a silent bug, because downstream FSM states treat such emissions as success and proceed past them.

This has concrete consequences for how the system expresses failure:

- **There is no `@review` tag suffix** and no `on_review:` FSM handler.  These have been removed; their presence is a static-validation error.  The canonical suffixes are `@done`, `@pass`, `@fail`, `@loop`, `@skipped`, `@error`.
- **There is no "needs review" control-flow state.**  `ticket.fields.needs_review` may exist as an informational marker, but nothing blocks waiting on it.
- **Every workflow that cannot mechanically proceed emits `@fail`.**  Parent FSM states route through `on_fail` into `terminal_failure`.  The develop cycle halts, the intent's status is set to `failed`, and the diagnostic report written by the failing workflow names the specific gap.
- **Terminal failure is the system asking for a systemic fix, not a review.**  When a cycle terminal-fails, the message to the next maintainer is "the system lacks the capability to handle this class of input; here is the gap."  The fix lives in code, configuration, or spec — not in an operator override.

### Terminal Failure Classes

Every terminal failure falls into one of four canonical classes.  Each is a distinct systemic-fix trigger; the diagnostic report should name the class and the specific gap so the next maintainer (human now, autonomous later) can land the right fix:

1. **Insufficient spec / bug description.**  The intent cannot be validated because the specification is incomplete or ambiguous.  Caught by `validate_intent`.  Systemic fix: improve the intent itself, or improve the spec-generation tooling.

2. **Insufficient architecture.**  The intent requires architectural context that is missing from the project's reference documents.  Caught by `validate_architecture`.  Systemic fix: add the missing architecture document, or widen what architecture-sufficiency checks accept.

3. **Quality / review loops fail to converge within limits.**  A fix loop (batch_quality, test_fix, fix_review, fix_sync_main_review) exhausted its retry budget without producing passing evidence.  Caught by the `max_iterations` cap on the loop state.  Systemic fix: analyse why the loop stalled — evidence too weak to target, planner hypothesis wrong, tool gap, prompt insufficiency — and close the class, not the instance.

4. **Mechanically unresolvable plan.**  The planner (or gate) has surveyed the failures, read the history, and concluded no mechanical approach exists — every viable path requires a product-level or system-level decision outside the current cycle's reach.  Caught by `test_fix_create_plan` emitting a plan report with `status=needs_review`, or by `ac_coverage_gate` finding an AC with no UAT, or by `check_regression_spec_integrity` finding a cross-capability contradiction.  Systemic fix: decide the product question that's blocking progress, land the required ACs or code, then revive the intent.

### Invariants this imposes

- No FSM state may declare `on_review:`.  Static validation rejects it.
- No workflow may emit `@review` as an exit suffix.  Static validation rejects `review:` keys in `exit_conditions:` blocks.
- Terminal conditions previously routed to `handle_review`-style human-wait states must route to `terminal_failure` instead.
- Prompts that used to direct Claude to "escalate via `--status needs_review` for human review" now direct Claude to terminal-fail with a diagnosis of the systemic gap.

---

## The Capability Matrix

The primary mechanism by which XGD produces and preserves evidence of correctness is the **Capability Matrix**.

The Capability Matrix is a structured, traceable network of artifacts that connects **intent → behavior → verification** in a way that is both human-readable and machine-checkable.

It is not a single document. It is the *relationship* between a small set of concrete artifacts that evolve together.

### Components of the Capability Matrix

The Capability Matrix is composed of the following layers:

### 1. Capabilities

Capabilities define *what the system can do* at a meaningful semantic level. They are:
- Finite and manageable in number
- Semantically coherent
- Stable across refactors

Capabilities are defined in `capabilities.yaml`.

Each capability owns one or more user stories and represents a durable slice of system behavior.

---

### 2. User Stories

User stories express **intent** in plain English. They describe *why* a behavior exists from a user or system perspective.

Key invariants:
- Every user story belongs to **exactly one capability**
- User stories are **generated by XGD** from expressed intent (e.g., an epic or interactive session)
- User stories are never treated as free-form user input

User stories are tracked in `backlog.md` and task documents (e.g., `task-T010.md`, `task-T020.md`).

Stories may be added, refined, deprecated, or removed as intent evolves — but they must always remain consistent with the Capability Matrix.

---

### 3. Acceptance Criteria (ACs)

Acceptance Criteria constrain user stories by defining **what it means for a story to be correctly implemented**.

Properties of good ACs:
- Behavioral, not implementation-specific
- Minimal but sufficient to cover the story’s intent
- Stable across refactors

Acceptance Criteria are defined alongside their user stories and form the contract that tests must satisfy.

---

### 4. User Acceptance Tests (UATs)

User Acceptance Tests are executable evidence that acceptance criteria are met by the implementation.

Rules:
- Each acceptance criterion must be verified by one or more UATs (unless explicitly exempted by story type)
- Passing UATs constitute executable evidence of correctness
- Failing or missing UATs represent gaps in evidence, not just test debt

---

### 5. Evidence Reports

XGD continuously synthesizes the state of the Capability Matrix into machine-generated reports, including:
- quality report ticket (type=report, report_kind=quality) — build, lint, test, and validation outcomes
- `proof.md` — a human-readable projection of the Capability Matrix showing coverage, gaps, and verification status

These reports do **not** assert correctness by default. They *honestly surface what is proven, what is unproven, and what is missing*.

Missing coverage is evidence of honesty, not failure.

---

## Evidence of Correctness

XGD does not claim that software is correct. Instead, it guarantees that:

> **All claims of correctness are backed by explicit, inspectable evidence — and all missing evidence is visible.**

If all UATs pass, then:
- All acceptance criteria are satisfied
- All user stories are implemented
- All capabilities are implemented *with respect to the Capability Matrix*

This is engineering correctness, not mathematical proof — and it is sufficient for safe evolution.

---

## Interaction Modes and the Capability Matrix

XGD supports multiple modes of development, but **all modes share a single invariant**:

> Every session must leave the Capability Matrix coherent and strictly richer for the code it touched.

### Specification-Driven Development

In specification-driven mode, XGD:
- Captures intent as an epic
- Derives user stories and acceptance criteria
- Implements code
- Generates UATs
- Produces evidence reports

This mode produces the strongest initial Capability Matrix, but it is not the only valid path.

---

### Interactive Mode 1: Prototype → Teardown → Rebuild

Purpose: Product and architectural discovery.

Characteristics:
- Code may be exploratory or disposable
- The authoritative output is *clarified intent*

Capability Matrix impact:
- Capabilities are refined
- User stories and ACs are clarified
- Insights are preserved even if code is discarded

The Capability Matrix grows even when the implementation is rebuilt.

---

### Interactive Mode 2: Free Coding → Shore-Up

Purpose: Rapid exploration with later formalization.

Characteristics:
- Code is produced interactively
- Intent may initially exist only implicitly

Capability Matrix impact:
- The same interactive session that performs free coding is responsible for:
  - identifying new or changed behaviors
  - generating corresponding user stories and ACs
- A headless reconciliation pass then:
  - generates UATs
  - validates coverage
  - updates evidence reports

Free coding is allowed. **Unattributed behavior is not.**

---

### Interactive Mode 3: Build → Fix

Purpose: Use XGD to scaffold correct architecture, then repair real-world algorithmic failures.

Characteristics:
- Architecture and intent are largely correct
- Reality forces fixes to heuristics or edge cases

Capability Matrix impact:
- Fixes must map to existing stories or introduce new stories explicitly
- Acceptance criteria are updated when behavior meaningfully changes
- Evidence is reconciled via the same mechanisms as in Mode 2

Silent semantic drift is disallowed.

---

## Refactoring and Evidence Preservation

Refactoring is a first-class activity in XGD.

Refactoring work:
- Preserves existing capability intent
- May add tests to better protect invariants
- Must not introduce new externally observable behavior unless explicitly reclassified as a feature

Refactor stories may reference affected feature capabilities without redefining them. Existing UATs for those capabilities remain authoritative evidence.

---

## Incremental Development: Ruthless Refactoring

XGD development is iterative. Each iteration builds on what works and **cleanly replaces** what changes.

### The Anti-Pattern: Additive Change

When implementing a new approach, the instinct is often to:
- Keep the old code path "just in case"
- Add mode detection to choose between old and new
- Create fallback behavior for backward compatibility

This feels safe. It is not. It is **complexity debt**:
- Two code paths to maintain
- Mode detection that can fail
- Confusion about which path is authoritative

### The XGD Principle: Replace, Don't Extend

When changing an implementation:

1. **Replace fully** — The new approach replaces the old; don't keep both
2. **Delete the old** — Not commented out, not behind a flag, deleted
3. **Tests validate correctness** — If tests pass, the new implementation is correct
4. **Git is the archive** — Old code lives in history, not in the codebase

This is NOT "start fresh every time." Working code stays. The principle applies only to **code being changed**.

### The Rule

> When replacing an approach, delete the old one. Tests validate correctness, not legacy code paths.

---

## Legacy Codebases

For legacy systems with no prior evidence:

- XGD draws a line in time
- All new or modified behavior moving forward must attach to the Capability Matrix
- Evidence accumulates incrementally

XGD does not attempt to reconstruct the past. It ensures the future is safe.

---

## Generalization and Avoiding Literalism

XGD is designed to operate across many projects, domains, and codebases. A persistent failure mode of both humans and LLMs is **implementing examples literally instead of understanding their intent**. This section exists explicitly to counter that tendency.

### The Generalization Principle

Whenever a specification, user story, or acceptance criterion contains an example, that example is illustrative — not prescriptive — unless explicitly stated otherwise.

The question XGD (and Claude) must always ask is:

> *What problem does this example stand in for?*

If an implementation hardcodes the example rather than solving the general problem, it has failed to meet the intent, even if tests pass.

### Example Failure Mode

If a specification shows:

- `source_roots = ["src/"]`

The intent is:
- *Detect source roots dynamically*

The failure is:
- Hardcoding `src/` anywhere in the implementation

An implementation that requires `src/` to exist has not generalized and therefore has not satisfied the capability.

### Required Checks Before Implementing

Before implementing any capability, story, or acceptance criterion, the following checks must be applied:

1. **Purpose Check**
   - What manual effort does this capability eliminate?
   - Does the implementation eliminate it, or merely relocate it?

2. **Hardcoding Check**
   - Does this code assume specific paths, names, tools, or layouts?
   - If so, should those be detected or configured instead?

3. **Scope Check**
   - Would this work on a project with a completely different structure?
   - If not, what assumptions are leaking into the design?

4. **Existing Capability Check**
   - Is there an existing capability that partially solves this?
   - Can this be generalized rather than duplicated?

### Why This Matters for Evidence of Correctness

Evidence of correctness is only meaningful if the behavior being verified is the *intended* behavior.

Tests that validate a hardcoded or overly specific implementation do not constitute strong evidence — they merely prove consistency with an example.

A correct Capability Matrix therefore requires:
- Acceptance criteria stated at the correct level of abstraction
- Tests that validate behavior, not coincidental structure
- Implementations that solve the general case implied by intent

### Summary

- Examples illustrate intent; they do not define it
- Generalization is a requirement, not an optimization
- Literal implementations undermine evidence of correctness
- When in doubt, prefer detection, configuration, and abstraction over assumptions

This principle applies across all interaction modes and all story types, including features, refactors, and test infrastructure.

---

## Summary

- XGD is an evidence-generation system, not a code generator
- The Capability Matrix is the core abstraction that connects intent, behavior, and verification
- Multiple development modes are supported, but all must preserve and extend the Capability Matrix
- Missing evidence is surfaced explicitly, not hidden
- Generalization is required for evidence to be meaningful

**When in doubt, ask:**
1. What capability does this affect?
2. What is the intended general behavior (not just the example)?
3. What executable evidence proves that behavior?

If those questions cannot be answered, the work is incomplete.

