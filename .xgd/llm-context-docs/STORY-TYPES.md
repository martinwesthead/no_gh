# Story Types: Reference and Classification Guide

**Purpose**: Define the six XGD story types, their execution constraints, and guidance for correct classification and decomposition.

**Status**: System documentation - DO NOT EDIT (maintained by XGD developers)

**Primary audience**: `generate_intent_plan` prompt (planner role) and story-generating assessor sessions.

---

## Core Principle

Story types describe **modes of development**, not persistent system intent. Only **feature stories** create durable intent. All other story types exist to evolve intent, evidence, or implementation.

Classification is determined by **effect on capabilities**, not by user-supplied labels ("bug", "cleanup", "feature"). Apply the reuse-first bias: prefer modifying what exists over adding parallel implementations.

---

## Story Type Definitions

| Type | Purpose | Creates Durable Intent? |
|------|---------|------------------------|
| **Feature** | Add new user-visible functionality | ✅ Yes |
| **Upgrade** | Change existing behavior (includes bug fixes) | No (modifies existing) |
| **Refactor** | Improve implementation without changing behavior | No |
| **Reconciliation** | Extend capability coverage for existing code | No (documents existing) |
| **Test Infrastructure** | Build test harnesses, fixtures, utilities | No |
| **Composition** | Verify cross-component integration in a sequential data flow | No (integration evidence only) |

### Feature
**Features introduce new capabilities.**

- Add new user stories, acceptance criteria, UATs
- Add or extend code to satisfy those UATs

**Key discriminator:** If the capability did not exist before, it is a feature. Features may depend on existing capabilities but must not re-express or replace them.

### Upgrade
**Upgrades evolve existing capabilities in place, extending their surface while preserving prior intent.**

- Extends existing capability buckets (may add behaviors)
- User stories, acceptance criteria, and UATs are modified
- Implementation updated *in place*
- All previously expressed intent must be preserved unless explicitly changed

**Key discriminator:** If the behavior extends an existing capability bucket (not introducing a new one), it is an upgrade. Upgrades must not introduce parallel implementations, screens, APIs, or commands unless explicitly instructed.

**Valid upgrade examples:** adding JSON/XML output to an existing CSV export; adding OAuth to existing password auth; adding filter options to an existing search.

**Invalid upgrade (requires feature story):** adding a plugin system where none existed; adding real-time collaboration to a single-user editor.

### Refactor
**Refactors change how the system is built, not what it does.**

- User stories and acceptance criteria are unchanged
- Code structure, storage, or architecture changes
- UATs must continue to prove the same acceptance criteria

**Key discriminator:** If user-visible behavior must remain identical, it is a refactor.

**Canonical example:** migrating system state from filesystem storage to ticket-based storage.

### Reconciliation
**Reconciliation changes understanding, not behavior.**

- Code is the source of truth; capability matrix is extended or corrected
- User stories, acceptance criteria, and UATs may be added or refined
- No runtime code changes are permitted

**Key discriminator:** If the goal is to document or evidence existing behavior, it is reconciliation. Reconciliation is often required before refactor or upgrade work to ensure adequate regression coverage.

### Test Infrastructure
**Test infrastructure enables testing but does not represent product behavior.**

- Adds or modifies test harnesses, utilities, or frameworks
- Never creates or modifies product capabilities

### Composition
**Composition verifies cross-component integration in a sequential data flow.**

- Writes integration UATs tracing data from entry point through components to observable exit
- Uses real component implementations — no mocking of internal components
- Mocks only at external system boundaries (databases, APIs, file systems)
- RED phase only — no GREEN phase; production code was implemented by component stories
- Exactly 1 task per composition story (pass-through decomposition)

**Key discriminator:** If 2+ previously-implemented components must cooperate in a sequential flow and the integration risk cannot be captured in any single component story's UATs, it is a composition.

**Composition trigger heuristic:**
- Use composition when 2+ components cooperate in a sequential flow (data passes A → B → C)
- Applies within a single surface — sequential flow pattern, not surface count, creates integration risk
- Do NOT use composition for a single component with complex internal logic, a simple point-to-point interaction, or cases where one component story's UATs can fully capture the integration risk

---

## Allowed and Forbidden Mutations

| Story Type | User Stories | Acceptance Criteria | UATs | Code | Key Constraint |
|------------|--------------|---------------------|------|------|----------------|
| **Feature** | Add new | Add new | Add new (RED→GREEN) | Add/modify | No unrelated changes |
| **Upgrade** | Modify existing | Modify/add/remove | Modify/add/remove (RED→GREEN) | Modify existing | No new capability buckets, no parallel implementations |
| **Refactor** | **NO CHANGE** | **NO CHANGE** | Adjust only if proving same ACs | Modify | Intent is immutable |
| **Reconciliation** | Add/modify to reflect existing | Add/modify | Add/modify to match code | **NO CHANGE** | Code is authoritative |
| **Test Infrastructure** | No | No | Optional (non-UAT) | Add/modify infra only | No product behavior |
| **Composition** | No | Add new (integration-focused) | Add new (RED only, no GREEN) | **NO CHANGE** | No new production code; fix-it targets production wiring, not tests |

---

## RED/GREEN Phase Rules

| Story Type | RED | GREEN |
|------------|-----|-------|
| **Feature** | Write failing tests for new ACs | Implement code to satisfy tests |
| **Upgrade** | Modify stories/ACs/UATs per delta; tests should fail | Update existing code paths; no parallel implementations |
| **Refactor** | SKIPPED | Restructure implementation; all existing UATs must stay green |
| **Reconciliation** | SKIPPED | Generate UATs for existing behavior; NO runtime code changes |
| **Test Infrastructure** | SKIPPED | Implement infrastructure; tests optional but must pass if present |
| **Composition** | Write integration UATs (real components, thin-mock at external boundaries) | SKIPPED — production code was implemented by component stories |

---

## Test Selection Rules

| Story Type | Test Selection |
|------------|----------------|
| **Feature** | Changed tests ∪ evidence set |
| **Upgrade** | Changed tests ∪ evidence set |
| **Refactor** | Evidence set ∪ changed tests (evidence set is PRIMARY) |
| **Reconciliation** | New/modified UATs ∪ evidence set |
| **Test Infrastructure** | Added tests if any; otherwise skip quality stage |
| **Composition** | New integration UATs ∪ evidence set (RED only; no GREEN) |

**Evidence Set**: Explicit list of UATs attached to the task that prove correctness. For refactor/upgrade, this ensures behavioral equivalence even when tests are unchanged.

---

## Task Contract Requirements

Every task prompt must include:

1. **Task Type**: Inherited from parent story
2. **Allowed Mutations**: What can be changed
3. **Forbidden Mutations**: What must NOT be changed
4. **Evidence Set**: UATs that prove correctness
5. **Exit Criteria**: What defines "done" for this type

---

## Bug Fixes

A bug is: **existing user stories not behaving as originally intended**.

- Intent must be clarified or corrected
- Tests must be updated to fail correctly
- Code must be updated to satisfy revised intent

**Bug fixes are treated as Upgrade stories.**

---

## Reuse-First Invariant

> **Prefer modifying existing code paths. Do not introduce parallel or v2 implementations unless explicitly authorized.**

This is enforced during execution and review.

---

## Classification Heuristics

Use these when classifying work:

| If… | Then… |
|-----|-------|
| The capability did not exist before | Feature |
| The capability exists but behaves differently | Upgrade |
| The capability behaves the same, built differently | Refactor |
| The capability exists but is undocumented or unproven | Reconciliation |
| The work enables testing only | Test Infrastructure |
| 2+ components must cooperate in a sequential flow that no single story can verify | Composition |

**Reuse-first bias:**
- Prefer **upgrade** over feature when existing capabilities can be modified
- Prefer **refactor** when behavior must remain identical
- Introduce **reconciliation** when evidence of existing behavior is insufficient
- Introduce **feature** only for genuinely new capabilities
- Introduce **composition** only when 2+ components cooperate in a sequential flow no single story can fully verify

**Upgrade vs Feature (most common failure mode):**
- If new behavior extends an existing capability bucket → **upgrade**
- If new behavior introduces a genuinely new capability bucket → **feature**
- Default: classify as upgrade if the new behavior extends an existing capability surface and preserves prior intent

**User labels vs system classification:** Treat user-supplied labels ("bug", "cleanup", "refactor", "feature") as advisory only. Classify by effect on capabilities.

---

## Interplay Patterns

### Feature + Upgrade (common)
Adding a new feature often requires changes to existing UX or APIs. Split the work: upgrade stories modify existing interactions; feature stories introduce genuinely new capabilities. Do not solve UX or API changes by adding parallel interfaces unless explicitly instructed.

### Feature + Composition (common)
When 2+ new feature stories implement cooperating components in a sequential data flow, a composition story verifies the integration end-to-end. Composition stories are always scheduled AFTER all composed feature stories complete. Do not verify integration inside individual feature story UATs.

### Refactor Requires Prior Reconciliation
Structural change requires evidence. If a refactor targets areas with insufficient capability coverage, introduce reconciliation stories first. This is a safety gate, not an optimization.

### A Single Request May Decompose Into Multiple Story Types
Common combinations: Upgrade + Feature, Reconciliation + Refactor, Reconciliation + Upgrade, Feature + Composition. Do not collapse work with different correctness rules into a single story.

---

## Examples

**"Add filtering to the workflow list and modernize the UI."**
- Upgrade story: modify existing workflow list UX
- Feature story: add new filtering capability
- ❌ Wrong: adding a parallel workflow list screen

**"Move system state from files to tickets."**
- Reconciliation stories (if coverage is insufficient)
- Refactor stories for implementation change
- ❌ Wrong: treating this as a feature or upgrade

---

## Summary

- Story types are defined by *change modality*, not user intent labels
- Prefer reuse, upgrade, and refactor over new features (reuse-first)
- Mixed-type decomposition is expected and encouraged
- RED phase only for Feature and Upgrade; Composition is RED-only with no GREEN
- Evidence sets ensure correctness validation across all types
