# Write Plan Prompt

Use this prompt in Phase 2 (after the spec is complete) to create a phase-based implementation plan.

---

## Instructions

1. Use this prompt in the **same conversation** where you created the spec
2. Do not start a new conversation — Claude Code needs context from the spec discussion
3. Paste this prompt after the spec is finalized

---

## The Prompt

```
# Write Implementation Plan from Spec

I need help breaking down this spec into a phase-based implementation plan my team can follow.

---

## Context

- The goal is to create a comprehensive phase-based implementation plan based on the spec document.
- This plan will be the source of truth that my team works from and updates.
- Each phase will be executed in a separate Claude Code conversation.

---

## Plan File Requirements

### Header Section

Include at the top of every plan:

# [Feature Name] - Implementation Plan

**Spec Reference:** `[path to spec file]`
**Created:** [date]
**Status:** Not Started

---

## Overview

[1-2 sentence description of what this plan accomplishes]

---

### Phase Structure

Each phase MUST follow this exact format:

## Phase [X]: [Phase Name]

**Status:** Not Started

### What to Build
[1-3 sentences describing the goal of this phase]

### Files to Create/Modify
- Create: `path/to/new/file.ts`
- Modify: `path/to/existing/file.ts`

### Implementation Notes
- [Key implementation detail 1]
- [Key implementation detail 2]
- Reference spec Section X.X for [specific details]

### Verification
- [ ] [Specific, testable criterion 1]
- [ ] [Specific, testable criterion 2]
- [ ] [Specific, testable criterion 3]
- [ ] All tests pass

---

## Verification Criteria Rules

The Verification section is critical. Each checkbox item must be:

1. **Specific** — Not "it works" but "API returns 200 with correct payload"
2. **Testable** — Can be verified by running a command, checking a file, or making an API call
3. **Atomic** — One thing per checkbox, not compound conditions
4. **Independent** — Can be checked without human judgment

**Good examples:**
- [ ] Migration runs without errors
- [ ] API endpoint returns 200: GET /api/v1/resource/
- [ ] Component renders without console errors
- [ ] Store selector returns expected data shape

**Bad examples:**
- [ ] It works correctly (too vague)
- [ ] User experience is good (requires judgment)
- [ ] Code is clean (subjective)

---

## Plan Organization Rules

**Structure:**
- Organize as sequential phases that build on each other
- Each phase should be a meaningful milestone (roughly 4-5 hours of focused work)
- Phases must NOT have circular dependencies
- Backend changes come before frontend changes that depend on them
- Database migrations come before model changes

**Final Phase Must Include:**
- Comprehensive testing
- Verification that all tests pass
- Manual verification checklist for critical user flows

---

## Format Rules

- Keep it concise and actionable
- Reference the spec for implementation details rather than duplicating them
- Include the file list for every phase (even if only 1-2 files)
- Every phase needs at least 3 verification checkboxes

---

## Output Location

Save the implementation plan to:
Documentation/Projects/[FEATURE_NAME]/Implementation-Plan.md
```

---

## After the Plan is Created

1. Review the plan carefully
2. Verify phases are appropriately scoped
3. Check that verification criteria are specific and testable
4. Request adjustments if needed
5. Once satisfied, proceed to Phase 3 (Execution)
