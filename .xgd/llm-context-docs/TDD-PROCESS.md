# TDD Process for XGD Projects

**Purpose**: This document describes the Test-Driven Development workflow used in XGD projects.

**Status**: System documentation - DO NOT EDIT (maintained by XGD developers)

---

## Overview

XGD uses a two-phase TDD workflow that ensures quality through tests-first development:

1. **RED Phase**: Write comprehensive tests that fail appropriately
2. **GREEN Phase**: Implement code to make tests pass

This approach ensures implementation correctness is validated by tests, not hopes and prayers.

## Phase 1: RED - Establish Test Foundation

### Objectives
- Create test files with comprehensive test cases
- Write complete tests (not stubs) covering all scenarios
- Verify tests fail for the right reasons (missing implementation, not compilation errors)
- Establish specification through tests

### Steps

1. **Research APIs** - Read actual dependency code; don't guess signatures. **CRITICAL**: Tests must compile cleanly.

2. **Write Complete Tests** - Each test covers ONE behavior with full assertions (not stubs). Use `test_component_behavior_condition` naming.

3. **Compile and Run** - Tests should compile cleanly and fail with assertion errors (not compilation errors). Failures indicate missing implementation.

### RED Phase Success Criteria

✅ Tests compile cleanly and fail with assertion errors (not compilation/import errors)

## Phase 2: GREEN - Build to Specification

### Objectives
- Create implementation files
- Write minimal code to satisfy tests
- Verify all tests pass
- Achieve coverage requirements (≥60% recommended, configurable in .xgd/config.yaml)
- Pass lint and build checks

### Steps

1. **Implement Minimal Solution** - Write simplest code that makes tests pass. Follow project patterns (see docs/reference/).

2. **Run Tests** - All tests must pass (no skipped tests).

3. **Verify Coverage** - Check coverage meets threshold (≥60% default, see .xgd/config.yaml).

4. **Run Quality Checks** - Lint clean, build success, all tests pass.

5. **Refactor for Clarity** - Improve readability while keeping tests passing.

### GREEN Phase Success Criteria

✅ All tests passing, coverage ≥60% (see .xgd/config.yaml), lint clean, build successful

## Composition Stories: RED-Only Model

Composition stories integrate existing components — production code already exists from component stories. The TDD model for composition is RED-only: there is no GREEN phase.

- **RED Phase**: Write integration UATs exercising the full composed flow end-to-end
- **No GREEN Phase**: Production code wiring already exists; composition is RED-only

When fix-it prompts fire for composition failures, the fix targets production code wiring — not the tests. Tests are correct (they define the expected composed behavior); the bug is in how components are wired together.

## Quality Gates (Non-Negotiable)

You MUST achieve ALL of the following:

- ✅ **Lint**: 0 errors, 0 warnings (NO EXCEPTIONS)
- ✅ **Tests**: All pass, coverage ≥threshold (NO EXCEPTIONS)
- ✅ **Build**: Success (NO EXCEPTIONS)

These are enforced by the quality check system and cannot be bypassed.

## Exception Policy

### Exceptions ARE Allowed For:

1. **Architectural Impossibilities**
   - Requirement conflicts with architecture
   - Technical constraint makes spec impossible
   - Must document in exceptions.yaml with rationale

2. **Missing Dependencies**
   - External system not available
   - Required API not yet implemented
   - Dependency version incompatible

3. **Ambiguous Requirements**
   - Specification unclear or contradictory
   - Need clarification from user
   - Multiple valid interpretations

### Exceptions Are NEVER Allowed For:

1. **Lint Errors** - Fix them, don't skip
2. **Test Failures** - Fix the code or tests
3. **Compilation Errors** - Fix the code
4. **Coverage Gaps** - Add more tests
5. **"Don't know how"** - Research the solution
6. **"Takes too long"** - Find a better approach

### Exception Documentation Format

If you must create an exception, document in `.xgd/artifacts/sprint-{sprint}/task-{task}/exceptions.yaml`:

```yaml
exceptions:
  - id: EXC-S1-T001-001
    type: architectural_conflict
    planned: "Import SystemWrappersKit directly"
    actual: "Used type-erased wrappers to avoid module import"
    reasoning: |
      Direct import would require Xcode project modifications that
      violate project structure constraints in checklist.md.
      Type-erased wrappers maintain same interface while avoiding
      module boundary violations.
    files_affected:
      - path/to/file.swift
    impact: "Added 70 lines of wrapper code"
    status: pending
```

## Next Steps

See **TEST-STRATEGY.md** for testing guidelines and **docs/reference/** for project architectural patterns.
