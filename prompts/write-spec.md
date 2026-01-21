# Write Spec Prompt

Use this prompt in Phase 2 to create a detailed specification from your PRD and mockups.

---

## Instructions

1. Start a new Claude Code conversation
2. Provide paths to your PRD and mockup files
3. Paste this prompt
4. Answer Claude Code's clarifying questions
5. Iterate until the spec is complete

---

## The Prompt

```
I want to write a spec for [FEATURE_NAME]. But I want to do so following the instructions below.

I want you to ask me clarifying questions to extract the logic from me that I'm expecting. This way the spec is written according to my desired logic and nothing else.

Understand this assignment, then ask me questions.

When you ask me questions:
- Format them with multiple choice answers for me to select from
- Clearly indicate which answer you believe is best for a minimally viable product
- Make sure any question you ask isn't already answered in the codebase or documentation — use the research-specialist sub-agent to check first

---

## Research Phase

Before asking any questions, use the research-specialist sub-agent to conduct deep parallel research into:

1. **Existing implementation** — Current screens, components, and user flows related to this feature
2. **Data model** — How this feature's data is structured, stored, and relates to other entities
3. **State management** — Stores, actions, and selectors that touch this feature
4. **Type definitions** — Existing types relevant to this feature
5. **Related features** — How this feature interacts with or depends on other functionality
6. **Project documentation** — Master Overview, existing specs, and any relevant docs

Compile findings into a structured summary.

---

## Discovery Output

After research, return to me with:

1. **Research Summary**
   - What exists today (screens, components, data flow)
   - How this feature connects to the broader architecture
   - Current assumptions embedded in the code

2. **Clarifying Questions**
   - User-facing behavior that isn't clearly defined
   - Edge cases that need decisions
   - Business logic ambiguities
   - API contract questions (request/response shapes, error states)
   - Data validation rules
   - Interactions with other features

Organize questions by category. Flag any that are blocking vs. nice-to-clarify.

---

## Iteration

After I answer your questions:
- Ask follow-up questions if my answers reveal new ambiguities
- Continue until all interactions and edge cases are clearly defined
- Confirm your understanding before drafting the spec

---

## Spec Requirements

The final specification must include:

1. **Overview** — What the feature does and why it matters
2. **User Stories** — Who does what and why
3. **Data Model** — Tables, fields, types, relationships, constraints
4. **API Endpoints** — Routes, methods, request/response schemas, auth requirements
5. **Business Logic** — Calculations, validations, rules
6. **State Management** — Store updates, selectors, optimistic updates
7. **UI/UX Behavior** — User flows, loading states, success/error feedback
8. **Edge Cases** — What happens when things go wrong or are unexpected
9. **Security Considerations** — Authorization, data access rules
10. **Future Considerations** — Known extensions or deferred scope (clearly marked as out of scope for now)

---

## Format

- Write the spec in Markdown
- Include code examples for complex logic or type definitions
- Be precise and unambiguous — this is a contract the team builds from
- Save the spec to: Documentation/Overviews and Summaries/[FEATURE_NAME]/
```

---

## Tips for Answering Questions

**Take your time.** Don't rush through the Q&A. Every ambiguity resolved here prevents bugs later.

**Be specific.** "It should work like normal" is not specific. Describe exact behavior.

**Resist scope creep.** If a question reveals a new feature need, note it for a future PRD rather than adding it now.

**Challenge recommendations.** Claude Code's recommended answers are educated guesses. If they don't match your vision, say so.
