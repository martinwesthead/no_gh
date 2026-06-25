# Task Prompt Template

**Purpose**: Template for creating streamlined task prompts (target: 150-250 lines).

**Status**: System documentation - DO NOT EDIT (maintained by XGD developers)

---

## Template Structure

```markdown
# Sprint {N} Task {N}: {Title}

**Task ID**: T{NNN}
**Story ID**: US{NNN}
**Dependencies**: {List of task IDs this depends on}

**System References**:
- See `docs/xgd/TDD-PROCESS.md` for TDD workflow
- See `docs/xgd/TEST-STRATEGY.md` for testing guidelines

**Project References**:
- See `docs/reference/` for project architecture
- Query checklist items: `xgd ticket list --type checklist_item`

## Objective

[2-3 sentences describing WHAT to build and WHY]

Example:
"Implement the capture screen UI with mic ring and halo animations to provide
visual feedback during conversation. The mic ring blooms based on user voice
activity, and the halo appears when Sanctum is speaking."

## Story Reference

**Story**: {story_uid} ({story_title})
**Acceptance Criteria**: {ac_uid_list}

To view full story details: `xgd ticket view {story_uid} --flags children`

*Do NOT copy story content here - reference by UID only.*

## Dependencies

**{TaskID} ({Task Name}) provides:**
- {Component/API/Data} - {What it does}
- {Integration point}

**This task receives:**
- {What inputs/triggers come from dependencies}

**This task provides:**
- {What outputs/APIs/components it creates for future tasks}

## Deliverables

### Files to Create/Modify

**New Files:**
- `path/to/ComponentName.swift` - {One sentence: purpose}
- `path/to/ComponentNameTests.swift` - {Test suite}

**Modified Files:**
- `path/to/existing.swift` - {What changes}

### Key Components

**ComponentName**:
- Purpose: {One sentence}
- Key responsibilities: {List 2-3 main jobs}
- Integration: {How it connects to dependencies}

[Repeat for each major component]

## Technical Constraints

[ONLY constraints unique to THIS task - not generic patterns]

**Example constraints**:
- Must use Director's async API (not sync wrappers)
- Mic ring size must match design spec (120pt diameter)
- Animation must respect Reduce Motion setting
- Must cleanup subscriptions in deinit to prevent leaks

**NOT included here** (see project references instead):
- Generic Swift patterns (see docs/reference/)
- TDD workflow (see docs/xgd/TDD-PROCESS.md)
- Test strategy (see docs/xgd/TEST-STRATEGY.md)
- Quality standards (see CLAUDE.md)

## Test Scenarios

[High-level scenarios, NOT prescriptive test names]

**UAT-Primary Philosophy**: UATs ARE your primary test suite. Unit tests are supplementary only.

**UAT Tests (3-6 per task) - PRIMARY**:
- Validate specific acceptance criteria from user story
- Test complete user workflow from CLI/UI entry to success
- Named: `test_UAT_AC{number}_{description}` (e.g., `test_UAT_AC12_accepts_basic_sync`)
- Each UAT tests through EXTERNAL interface (CLI subprocess, HTTP, public API)
- **These ARE your tests** — all test functions must link to a capability matrix AC


**Anti-Patterns to Avoid**:
- Same AC scenario tested by multiple UATs without additional coverage (duplicate)
- Interface existence tests (language enforces this)
- Both parameterized AND individual tests for same case (pick ONE)
- Trivial tests (getter/setter, idempotency)

**Parameterization**:
- {Set of inputs that test same logic} - use `@pytest.mark.parametrize` or loop
- Consolidates multiple similar tests into ONE

See `docs/xgd/TEST-STRATEGY.md` for complete guidelines.

## Success Criteria

After completing this task, verify:
- [ ] All deliverables created
- [ ] Tests written and passing (see TDD-PROCESS.md for workflow)
- [ ] Coverage ≥ configured minimum (see .xgd/config.yaml quality.min_coverage_percent, default 60%)
- [ ] Lint clean (0 errors, 0 warnings)
- [ ] Build successful
- [ ] Integration with dependencies verified
- [ ] implementation.yaml updated with new files

## Optional Sections

### Implementation Notes (if needed)

[Only include if there are non-obvious implementation details]

**Example**:
- Voice activity detection: Calculate bloom level from token frequency over 1s window
- Use exponential moving average for smooth transitions
- Reset silence timer on each new token

### Edge Cases (if unique to task)

[Only include if there are task-specific gotchas not covered elsewhere]

**Example**:
- Screen rotation: Ensure halo fills entire screen in both orientations
- Safe area: Halo ignores safe area, but captions respect it
```

## Usage Guidelines

### What Makes a Good Task Prompt

✅ **Good**:
- Clear objective (what + why)
- Focused deliverables
- Specific technical constraints for THIS task
- High-level test scenarios (not prescriptive)
- References system/project docs instead of repeating them

❌ **Bad**:
- Generic TDD/architectural explanations (use references)
- Code examples and skeletons (Claude can figure it out)
- Prescriptive test names ("test_component_method_condition")
- Repetitive quality standards (in CLAUDE.md)
- Implementation details Claude can derive from tests

### Length Guidelines

**Target**: 150-250 lines total

**Section lengths**:
- Objective: 2-3 sentences
- Story Reference: 3-5 lines (UIDs only, not content)
- Dependencies: 10-20 lines
- Deliverables: 20-30 lines
- Technical Constraints: 10-20 lines (unique to task only)
- Test Scenarios: 15-25 lines
- Success Criteria: 5-10 lines
- Optional sections: 20-40 lines if needed

**What to cut if over 250 lines**:
1. Code examples (Claude can figure it out)
2. Generic patterns (reference project docs)
3. Detailed test descriptions (use high-level scenarios)
4. Implementation details (emerge from TDD)

### When to Add Optional Sections

**Implementation Notes**:
- Only if there's a non-obvious algorithm or approach
- Example: "Use exponential moving average for smooth animation"
- NOT for obvious patterns like "use dependency injection"

**Edge Cases**:
- Only if there are unique gotchas for this task
- Example: "Halo must ignore safe area but captions respect it"
- NOT for general concepts like "handle nil values"

## Examples

Task prompts are stored as tickets. Query them with:
`xgd ticket list --type task --filter fields.sprint_uid=<sprint_uid>`

**Good task tickets** have:
- Concise objectives (2-3 sentences)
- Focused deliverables
- Specific constraints for THIS task only

## Workflow

1. **Start with template**: Copy this structure
2. **Fill in specifics**: Objective, story, deliverables
3. **Add constraints**: Only unique to this task
4. **Define test scenarios**: High-level, not prescriptive
5. **Review length**: Cut if over 250 lines
6. **Reference docs**: Point to xgd/ and project docs
7. **Validate**: Can Claude implement from this prompt?

## Key Principle

**Less is more**: Give Claude the goal and constraints, let TDD and architecture guides fill in the details.
