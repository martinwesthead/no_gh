# Test Strategy for XGD Projects

**Purpose**: Guidelines for writing effective tests that balance coverage with efficiency.

**Status**: System documentation - DO NOT EDIT (maintained by XGD developers)

---

## Core Principles

**Goal**: Achieve meaningful test coverage (≥60% recommended) with minimal, focused tests.

**Philosophy**: Test behavior, not implementation. Focus on what matters.

**Coverage Note**: Default 60% balances quality and velocity. Higher thresholds (70%+) significantly slow development. Configured in .xgd/config.yaml.

## User Acceptance Tests (UATs)

**Purpose**: Validate that user stories deliver the value promised in acceptance criteria.

**When to write**: Assigned during sprint planning, implemented in tasks when infrastructure exists.

**Characteristics**:
- Tests complete user workflow from entry point to success
- Validates specific acceptance criteria from user story
- Uses real components - minimal mocking (only external systems)

**Naming Convention (MANDATORY)**:

Every test function must use this pattern:
- UAT: `test_UAT_AC{number}_{description}` — links to capability matrix AC

**Unit tests are prohibited.** Every test must be traceable to an AC.

**Structure**: UATs use Arrange-Act-Assert pattern to validate end-to-end user workflows.

**Sprint completion**: All assigned UATs MUST pass before sprint can be marked complete.

## Test Safety: Blocking Dangerous Operations

XGD tests must never perform destructive operations against live systems. The test safety guard blocks dangerous actions (spawning real Claude sessions, modifying production data) unless the test explicitly opts in via environment variables.

**Guard mechanism**: Before executing operations that could affect external systems, XGD checks for opt-in environment variables. If none are set and the code detects a test context (via `PYTEST_CURRENT_TEST`), the operation is blocked with a clear error.

**Opt-in environment variables**:
- `XGD_TEST_MODE` — set to a specific mode string (e.g., `bootstrap_sprint_test`, `skip_workflows`, `fail_workflows`) to control test behavior
- `XGD_TESTING` — set to any truthy value to indicate a test environment
- `XGD_ALLOW_REAL_CLAUDE` — set to allow tests to spawn real Claude Code sessions (use with caution)

**Why this exists**: Without the guard, a test bug could spawn dozens of Claude sessions, modify real tickets, or corrupt live workflow state. The opt-in model ensures destructive operations only happen when the test author has explicitly considered the consequences.

**How tests must opt in**:
1. Set the appropriate environment variable in the test fixture or setup
2. Use `monkeypatch.setenv()` for pytest-based tests
3. Document why the opt-in is needed in the test docstring

## Integration Testing & Mocking Strategy

### The Thin Mock Strategy

**Rule**: Mock only the external API layer, never internal components.

### Summary: Mocking Hierarchy

| Layer | Mock? | Reason |
|-------|-------|--------|
| External APIs (Stripe, AWS, etc.) | Yes | Cost, speed, determinism |
| Database/filesystem in tests | Sometimes | Use temp dirs, test DBs |
| Internal components | No | Hides integration bugs |
| Configuration loading | No | Must verify real config works |
| Data transformation | No | Must verify real pipeline |

## Composition Testing: Thin-Mock Full-Flow Strategy

Composition stories verify that existing components work together correctly. Composition testing uses the thin-mock full-flow strategy:

- **Real components required**: All internal components must be real — no internal mocking allowed. Mocking internal components hides wiring bugs, which is exactly what composition tests exist to catch.
- **Thin-mock at external boundaries only**: Mock only external system boundaries (APIs, databases, third-party services).
- **Full-flow coverage**: Each test traces data from entry point through all composed components to an observable exit point.

## Test Count Guidelines

### UAT-Primary Testing (3-9 tests per task)

**Target Distribution**:
- **UATs**: 3-6 per task (one per acceptance criterion) - PRIMARY

## Coverage Interpretation

**Target**: ≥60% (default) - 60% of lines executed during tests. Configured in .xgd/config.yaml.

## Test Speed

**Target**: Full test suite completes in <10 seconds.

## Summary

**XGD testing policy**:
- **8-12 meaningful tests per task** (5-7 happy path, 2-3 critical errors, 1-2 edge cases)
- **≥60% coverage** (configured in .xgd/config.yaml; higher thresholds slow velocity)
- **2-5 broad test suites** for entire project (execution boundaries, not organizational preference)
- **Full suite in <10 seconds**

**Remember**: Meaningful tests > more tests.
