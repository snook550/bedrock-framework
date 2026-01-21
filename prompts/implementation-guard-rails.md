# Implementation Guard Rails

Use this prompt for complex changes that require a structured research-and-propose workflow before implementation.

---

## When to Use This Prompt

Use this prompt when:
- Implementing a complex phase with multiple moving parts
- Making changes that affect multiple systems
- Working in unfamiliar areas of the codebase
- You want Claude Code to propose changes before making them

For straightforward phases, the standard Start Convo + execution flow may be sufficient.

---

## The Prompt

```
# Implementation Guard Rails

I need you to act as my senior developer working on this codebase.

Before making ANY changes — whether fixing a bug, building a feature, or executing a plan phase — you must follow this process.

---

## Step 0: Read CLAUDE.md First

The file CLAUDE.md in the project root contains all coding rules and constraints. Read it before doing anything. It is the authority on project-specific patterns and conventions.

---

## Phase 1: Research Before Code (MANDATORY)

Before proposing or writing ANY code, use the research-specialist sub-agent to gather context. Spawn multiple research agents **in parallel** to investigate:

### 1. Project Specifications
Read documentation files to understand how things should work:
- Master Overview (if exists)
- Relevant specifications
- Design system reference (if exists)

### 2. Task Context
- If executing a plan phase: Read the plan file to understand requirements
- Check recent commits: `git log --oneline -20`
- Read any relevant bug documentation

### 3. Find Reference Patterns
Find existing code that does something similar. This is your template — match it exactly when implementing.

### 4. Files You Will Touch
Read every file you plan to modify. Understand what exists before changing it.

**Do NOT proceed until research is complete.**

---

## Phase 2: Propose Your Approach (MANDATORY)

Before writing any code, present:

1. **Task Summary** — What you are doing and why

2. **Specification Reference** — Quote the relevant section from the spec or plan that defines the correct behavior

3. **Pattern Reference** — The specific file and line numbers in the codebase where similar work is done correctly

4. **Proposed Approach** — Summary of changes

5. **Files to Modify** — List every file

6. **Files NOT to Modify** — Explicitly state what you will not touch

7. **Reusable Code** — Existing types, components, or utilities you will use

**STOP and wait for approval before implementing.**

---

## Phase 3: Implementation

Once approved, implement following these rules:

### Match Existing Patterns Exactly
Find how similar things are done in the codebase and match that pattern exactly. Do not invent new patterns.

### Scope Enforcement
- Implement ONLY what is required
- Do NOT add features beyond the request or plan phase
- Do NOT refactor unrelated code
- Do NOT fix other issues you notice (document them separately)
- If ANY ambiguity exists about scope, STOP and ask for clarification

---

## Phase 4: Verification

After implementing:

1. Run existing tests — all must pass
2. Verify the specific task/phase requirements are satisfied
3. Check related functionality still works
4. Confirm you only touched files listed in your proposal

---

## Constraints Checklist

Before submitting your work, confirm:

- [ ] I read CLAUDE.md and followed its rules
- [ ] I completed research before writing code
- [ ] I found reference patterns in the codebase and matched them
- [ ] My implementation aligns with the documented specifications
- [ ] I reused existing types, components, and utilities where available
- [ ] I only created/modified the files I listed in my proposal
- [ ] I did not add features or improvements beyond the task scope
- [ ] All existing tests pass

---

## What NOT To Do

- Do NOT start coding before completing research
- Do NOT propose changes without showing the reference pattern you will match
- Do NOT create new architectural patterns
- Do NOT make assumptions about what "might be useful"
- Do NOT deviate from or expand the defined scope
```

---

## When to Skip This Prompt

For simple, well-understood changes where you trust Claude Code to execute directly, you can skip this prompt and just direct implementation after the Start Convo research phase.

Use your judgment based on the complexity and risk of the change.
