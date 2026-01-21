# Phase 3: Execution

This is the implementation phase. You will build the feature one phase at a time, with each phase getting its own fresh Claude Code conversation.

---

## Prerequisites

- Completed Phase 2 deliverables:
  - Detailed specification in `Documentation/Overviews and Summaries/[Feature Name]/`
  - Implementation plan in `Documentation/Projects/[Feature Name]/`
- Claude Code CLI installed and configured
- Access to the project codebase

---

## The Execution Cycle

For each phase in the implementation plan:

1. **Prepare** — Update the Start Convo prompt with current project paths
2. **Research** — Claude Code familiarizes itself with the codebase and project
3. **Focus** — Direct Claude Code to the specific phase
4. **Execute** — Claude Code implements only that phase
5. **Test** — You verify the implementation works correctly
6. **Document** — Claude Code writes summaries and commits changes
7. **Reset** — Exit and clear the terminal
8. **Repeat** — Start a new conversation for the next phase

---

## Step 1: Prepare the Start Convo Prompt

Before each new conversation, customize the Start Convo prompt:

1. Open `prompts/start-convo.md`
2. Update the project-specific section with paths to:
   - The implementation plan for the current feature
   - The specification document
   - Any relevant phase-specific information
3. Indicate which phase you're about to work on

**Example:**
```markdown
# Specific Project Files:

Here is the implementation plan we're working on:
'Documentation/Projects/[Feature Name]/Implementation-Plan.md'

Here is the detailed spec:
'Documentation/Overviews and Summaries/[Feature Name]/[Feature]-Specification.md'

I am ready to start working on Phase 2 of this plan.
```

---

## Step 2: Start a New Conversation

1. Open your terminal.
2. Navigate to the project root directory.
3. Start Claude Code.
4. Paste the entire contents of your customized Start Convo prompt.

Claude Code will:
- Use research sub-agents to familiarize itself with the codebase
- Use research sub-agents to understand the specific project files
- Return a summary of its understanding

Wait for Claude Code to complete research before proceeding.

---

## Step 3: Focus on the Specific Phase

Once Claude Code confirms its understanding:

1. Tell Claude Code which phase you want to work on.
2. Ask it to use research sub-agents to deeply understand that specific phase.

**Example message:**
```
Good. Now I want to focus on Phase 2 of the implementation plan.

Use the research-specialist sub-agent to familiarize yourself with:
- Everything required for Phase 2
- The relevant sections of the spec
- Any existing code that Phase 2 will modify or interact with

Do not make any changes yet. Just research and confirm your understanding.
```

Wait for confirmation before proceeding.

---

## Step 4: Execute the Phase

Once Claude Code understands the phase:

**Example message:**
```
Execute and implement Phase 2 of the plan.

Critical requirements:
- Follow the spec and implementation plan exactly
- No scope creep — only implement what Phase 2 specifies
- Use the minimum viable code changes possible
- Follow existing patterns in the codebase
- Use the research-specialist sub-agent for any research needed during implementation

Begin implementation.
```

Let Claude Code work until it reports completion.

---

## Step 5: Test the Implementation

Once Claude Code reports that the phase is complete:

1. Test the implementation locally.
2. Verify all acceptance criteria from the plan are met.
3. Check for regressions in existing functionality.

**If tests pass:** Proceed to Step 6.

**If tests fail:**
1. Report the specific failures to Claude Code.
2. Let Claude Code investigate and fix the issues.
3. Test again.
4. Repeat until all tests pass.

**Example message for failures:**
```
The implementation has an issue. When I [action], I get this error:

[paste error message or describe the problem]

Please investigate and fix this issue.
```

---

## Step 6: Document and Finalize

After confirming everything works, send the Document Work prompt:

```
Good work.

I need you to document everything you accomplished:

1. Write a phase-specific summary document and save it in the same directory
   as the implementation plan. This summary should enable any team member to
   quickly understand what was built in this phase.

2. Update the implementation plan by marking completed items with [x].

3. Commit all changes (code and documentation) to git.
```

The full Document Work prompt is in `prompts/document-work.md`.

**Model tip:** After implementation is complete, consider switching to Sonnet 4.5 for the documentation step. Sonnet is more verbose and detailed, making it better for writing comprehensive summaries.

---

## Step 7: Reset for the Next Phase

After Claude Code finishes documenting:

1. Type `/exit` to exit Claude Code.
2. Type `clear` in your terminal to clear the screen completely.

**Critical:** Do NOT continue in the same conversation. Each phase must start with a fresh Claude Code session to ensure Claude Code properly re-reads the codebase and sees changes from previous phases.

---

## Step 8: Repeat

Go back to Step 1 and repeat for the next phase.

Continue until:
- All phases in the implementation plan are complete
- All code is committed
- All functionality is tested

---

## Handling Bugs

Bugs discovered during testing fall into two categories:

**Phase-blocking bugs** (must fix before proceeding):
- Keep working in the current conversation
- Report the bug to Claude Code
- Iterate until fixed
- Document the fix in the phase summary

**Non-blocking bugs** (can fix later):
- Create an issue document in `Documentation/Bugs and Issues/`
- Use a naming convention like `Issue-XXX-[Brief Description].md`
- Include: description, steps to reproduce, expected vs actual behavior
- Continue with the current phase
- Address the bug in a future session

---

## Directory Structure After Execution

After completing all phases:

```
Documentation/Projects/[Feature Name]/
├── Implementation-Plan.md (with all items checked)
├── Phase-1-Summary.md
├── Phase-2-Summary.md
├── Phase-3-Summary.md
└── ... (additional phase summaries)
```

---

## Phase Checklist

For each phase, verify:

- [ ] Start Convo prompt updated with current project paths
- [ ] Fresh Claude Code conversation started
- [ ] Claude Code researched the codebase (research sub-agents)
- [ ] Claude Code researched the specific project (research sub-agents)
- [ ] Claude Code researched the specific phase (research sub-agents)
- [ ] Phase implemented with no scope creep
- [ ] Implementation tested locally
- [ ] All tests pass
- [ ] Phase summary document created
- [ ] Implementation plan updated with checkmarks
- [ ] Changes committed to git
- [ ] Terminal exited and cleared

---

## Completion

The feature is complete when:

1. All phases in the implementation plan are checked off
2. All code is committed
3. All functionality works correctly in testing
4. Phase summaries exist for every phase
