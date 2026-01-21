# The Bedrock Process Overview

The Bedrock Framework uses a 3-phase workflow to transform ideas into working software.

---

## The Three Phases

### Phase 1: Mock Up

**Purpose:** Capture your raw idea and turn it into something tangible.

**Input:** A vague idea in your head.

**Output:**
- A PRD (Product Requirements Document) in markdown
- Visual mockup screenshots

**Tools:** Voice memo app, Claude.ai (web), AI image generator

**Time:** 30-60 minutes per feature

---

### Phase 2: Spec Creation

**Purpose:** Transform your PRD and mockups into detailed technical requirements and a build plan.

**Input:** PRD and mockup screenshots from Phase 1.

**Output:**
- A detailed specification document
- A phase-based implementation plan

**Tools:** Claude Code CLI

**Time:** 1-2 hours per feature (mostly Q&A with Claude Code)

---

### Phase 3: Execution

**Purpose:** Build the feature one phase at a time.

**Input:** Specification and implementation plan from Phase 2.

**Output:**
- Working code, committed to git
- Phase summary documents
- Updated implementation plan with checkmarks

**Tools:** Claude Code CLI

**Time:** Varies by feature complexity

---

## Why This Order Matters

### Phase 1 Forces Clarity

Recording a voice memo forces you to articulate what you actually want. The transcription process and PRD creation with Claude.ai refines vague thoughts into concrete requirements.

Without Phase 1, you start coding with an unclear picture and make it up as you go.

### Phase 2 Surfaces Edge Cases

The Q&A process with Claude Code systematically identifies ambiguities, edge cases, and missing requirements. By the time the spec is written, most "what ifs" have been answered.

Without Phase 2, you discover edge cases mid-implementation and make ad-hoc decisions that may conflict with each other.

### Phase 3 Ensures Quality

Breaking implementation into discrete phases with fresh conversations ensures:
- Claude Code sees the current state of the codebase (including recent changes)
- Each phase is a manageable, testable unit
- Documentation is written while context is fresh

Without Phase 3's structure, long conversations accumulate confusion and changes get made without proper context.

---

## The Fresh Conversation Pattern

A critical aspect of Phase 3 is starting a **fresh Claude Code conversation for each phase**.

Why this matters:

1. **Context refresh:** Claude Code re-reads the codebase and sees changes from previous phases
2. **No accumulated confusion:** Long conversations degrade in quality
3. **Clean research:** Each phase begins with fresh research sub-agents

After completing a phase:
1. Type `/exit` to end the conversation
2. Type `clear` to clear your terminal
3. Start a new conversation for the next phase

Do NOT continue in the same conversation across phases.

---

## Model Selection Strategy

Use different models for different tasks:

**Opus 4.5 (best available model)** for:
- Implementation (Phase 3 coding work)
- Complex specification writing (Phase 2)
- Any task requiring strong reasoning

**Sonnet 4.5 (larger context window)** for:
- Writing phase summaries after implementation
- Writing team updates
- Documentation that requires processing lots of context
- Summarizing what was built

The pattern: Use Opus to do the hard thinking, then use Sonnet to document what was done.

Sonnet is often more verbose and detailed than Opus, making it better suited for comprehensive documentation.

---

## Next Steps

- [Phase 1: Mock Up](phase-1-mock-up.md) — Start here for a new feature
- [Phase 2: Spec Creation](phase-2-spec-creation.md) — After you have PRD and mockups
- [Phase 3: Execution](phase-3-execution.md) — After you have spec and plan
