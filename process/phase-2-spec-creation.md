# Phase 2: Spec Creation

This phase transforms your PRD and visual mockups into a detailed technical specification, followed by a phase-based implementation plan.

---

## Prerequisites

- Completed Phase 1 deliverables:
  - PRD file in your feature folder
  - Screenshot mockups in your feature folder
- Claude Code CLI installed and configured
- Access to the project codebase

---

## Step 1: Verify Your Feature Folder

Confirm your feature folder exists and contains the required files:

```
Documentation/Overviews and Summaries/[Feature Name]/
├── PRD.md
├── Screen-1.png
├── Screen-2.png
└── ... (additional screenshots)
```

---

## Step 2: Start the Spec Conversation

1. Open Claude Code in your terminal.
2. Navigate to the project root directory.
3. In your first message, provide:
   - The path to your PRD file
   - The paths to your screenshot mockups
   - The Write Spec prompt (from `prompts/write-spec.md`)

**Example first message:**
```
I want to create a spec for the [Feature Name] feature.

Here is the PRD:
'Documentation/Overviews and Summaries/[Feature Name]/PRD.md'

Here are the mockup screenshots:
'Documentation/Overviews and Summaries/[Feature Name]/Screen-1.png'
'Documentation/Overviews and Summaries/[Feature Name]/Screen-2.png'

[paste contents of write-spec.md prompt here]
```

---

## Step 3: Answer Clarifying Questions

Claude Code will:
1. Use research sub-agents to investigate your existing codebase
2. Return a research summary
3. Provide a list of clarifying questions organized by category
4. Recommend answers for each question

Your task:

1. Copy Claude Code's questions into a text editor.
2. Review each question and the recommended answer.
3. Write your answer for each question:
   - Accept the recommended answer if it's correct
   - Provide a different answer if needed
   - Add context or constraints as necessary
4. Copy your answers back into Claude Code.

**Example format for your responses:**
```
**Question 1:** Should [X] happen when [Y]?
**Your Answer:** Yes, and it should also [Z].

**Question 2:** What happens if the user [action]?
**Your Answer:** Show an error message: "[message text]"
```

---

## Step 4: Iterate Until Complete

1. Claude Code may ask follow-up questions based on your answers.
2. Continue the back-and-forth process until:
   - All ambiguities are resolved
   - All edge cases are defined
   - Claude Code confirms it has enough information

This typically takes 2-4 rounds of questions and answers.

**Don't rush this step.** Every ambiguity resolved here is a bug prevented later.

---

## Step 5: Generate the Specification

Once all questions are answered:

1. Claude Code will write a detailed specification document.
2. The spec will be saved in your feature folder.
3. Review the spec to ensure it captures all decisions made during Q&A.
4. If anything is missing or incorrect, ask Claude Code to update it.

The specification should include:
- Overview
- User Stories
- Data Model
- API Endpoints (if applicable)
- Business Logic
- State Management
- UI/UX Behavior
- Edge Cases
- Security Considerations
- Future Considerations (marked as out of scope)

---

## Step 6: Create the Implementation Plan

**In the same conversation** (do not start a new chat):

1. Give Claude Code the Write Plan prompt (from `prompts/write-plan.md`).
2. Tell Claude Code where to save the plan.

**Example message:**
```
Now I need you to create a phase-based implementation plan from this spec.

[paste contents of write-plan.md]

Save the plan in a new folder: Documentation/Projects/[Feature Name]/
```

---

## Step 7: Review the Implementation Plan

Claude Code will create:

```
Documentation/Projects/[Feature Name]/
└── Implementation-Plan.md
```

The plan will include:
- Sequential phases that build on each other
- Each phase scoped to roughly 4-5 hours of focused work
- For each phase:
  - What to build
  - Which files to create/modify
  - Key implementation notes
  - Verification criteria (checkboxes)

Review the plan and request any adjustments before proceeding to Phase 3.

---

## Deliverables

By the end of Phase 2, you should have:

- A detailed specification document in `Documentation/Overviews and Summaries/[Feature Name]/`
- A phase-based implementation plan in `Documentation/Projects/[Feature Name]/`

---

## Common Mistakes

**Skipping questions:** Accepting all recommended answers without thinking. Claude Code's recommendations are guesses based on patterns — you know your requirements better.

**Scope creep during Q&A:** Adding features while answering questions. If a question reveals a new feature need, note it for a future PRD.

**Vague verification criteria:** "It should work correctly" is not verifiable. Use specific, testable criteria.

**Too few phases:** Cramming everything into 2-3 phases. More, smaller phases are easier to implement and test.

**Too many phases:** Breaking down obvious work into unnecessary granularity. Each phase should be a meaningful milestone.

---

## Next Step

Proceed to **Phase 3: Execution** to build the feature one phase at a time.
