# Coding Standards

**Purpose**: Concrete rules for keeping the codebase clean during implementation.

**Status**: System documentation - DO NOT EDIT (maintained by XGD developers)

---

## Codebase Hygiene

These anti-patterns accumulate technical debt. Check for and avoid them during implementation.

### 1. Duplicate Files

**Problem**: Same logical component defined in multiple locations.

**Rule**: ONE authoritative location per component. Before creating a new file, search for existing files with similar names or purposes. If found, update the existing file.

### 2. Version Suffixes (V2, V3)

**Problem**: Creating `foo_v2.py` instead of updating `foo.py`.

**Rule**: Update in place. Git is version history. If a breaking change is needed, replace the original and communicate via commit message.

### 3. Test Files in Production Directories

**Problem**: `test_*.yaml` or `test_*.py` files mixed with production code.

**Rule**: Test fixtures belong in `tests/`. Production code directories contain only production code.

### 4. Orphaned Files

**Problem**: Replaced files not deleted, left "just in case."

**Rule**: Delete old files in the same commit that introduces their replacements. Update all references. Verify with grep that no stale references remain.

### 5. Inconsistent Directory Structure

**Problem**: Some files in a subdirectory, some in the parent, with no clear organizational principle.

**Rule**: Flat structure unless there is a documented reason for subdirectories. If subdirectories exist, their purpose must be obvious from naming.

---

## Implementation Checklist

Before committing, verify:

- [ ] No new files duplicate existing ones (search first)
- [ ] No `_v2` / `_v3` suffixes introduced (update in place)
- [ ] No test files added to production directories
- [ ] All replaced files deleted (not commented out, not flagged)
- [ ] All references to deleted/renamed files updated
- [ ] Grep confirms no stale references remain
