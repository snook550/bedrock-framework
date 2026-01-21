# Bedrock Framework

A documentation-first development methodology for building software with Claude Code.

---

## Philosophy

**English documentation is your true source code.**

The Bedrock Framework inverts the traditional relationship between documentation and code. Instead of writing code and then documenting it, you write documentation first and let Claude Code generate the code from it.

You don't work in your code files. You work in your documentation folder. If your documentation is complete and unambiguous, Claude Code can generate the implementation perfectly. The code becomes an ephemeral output—something that can be regenerated from the specification at any time.

This approach transforms the developer from a *writer of code* into an *architect of context*.

---

## Core Principles

### 1. Documentation is the Bedrock

Your `/Documentation` folder is the foundation everything else builds upon. It contains:

- **Master Overview** — What you're building and why
- **Specifications** — Detailed technical requirements for each feature
- **Implementation Plans** — Phase-by-phase breakdown of how to build each feature
- **Phase Summaries** — What was actually built (written after each phase)

When documentation is thorough, implementation becomes mechanical.

### 2. Context Engineering Over Prompt Engineering

A single clever prompt won't build your app. What matters is how much relevant context Claude Code has when it starts working.

The Bedrock Framework uses **research sub-agents** to load context efficiently. Before writing any code, Claude Code spawns multiple research agents in parallel to read your documentation and understand your codebase. This means the main conversation gets a distilled summary rather than raw text, preserving context window space for actual implementation.

### 3. Fresh Conversations Per Phase

Each implementation phase gets its own fresh Claude Code conversation. This ensures:

- Claude Code re-reads the codebase and sees changes from previous phases
- No accumulated confusion from long conversations
- Clean context for each unit of work

### 4. Use the Right Model for the Task

- **Opus 4.5** (or the best available model) for implementation — You want maximum reasoning capability when writing code
- **Sonnet 4.5** (or models with larger context windows) for documentation and summarization — After implementation is complete, switch to a model optimized for processing large amounts of context to write phase summaries and team updates

Sonnet is often more verbose and detailed than Opus, making it better suited for documentation tasks. Use Opus to do the hard thinking, then use Sonnet to document what was done.

---

## The 3-Phase Workflow

### Phase 1: Mock Up

Transform a raw idea into a visual mockup and PRD (Product Requirements Document).

1. Record a voice memo describing your feature
2. Use Claude.ai to turn the transcript into a structured PRD
3. Use an AI image tool to generate visual mockups
4. Save the PRD and screenshots in your documentation folder

**Output:** A feature folder containing a PRD and mockup screenshots.

### Phase 2: Spec Creation

Transform your PRD and mockups into a detailed technical specification and implementation plan.

1. Start a Claude Code conversation
2. Use the **Write Spec** prompt to extract requirements through Q&A
3. Answer Claude Code's clarifying questions until all ambiguities are resolved
4. Generate the specification document
5. Use the **Write Plan** prompt to create a phase-based implementation plan

**Output:** A specification document and a phase-based implementation plan.

### Phase 3: Execution

Implement the feature one phase at a time.

For each phase:
1. Start a **fresh** Claude Code conversation
2. Use the **Start Convo** prompt to load context
3. Direct Claude Code to research and implement only that phase
4. Test the implementation
5. Use the **Document Work** prompt to create phase summary and commit
6. Exit, clear terminal, repeat for next phase

**Output:** Working code, committed to git, with documentation of what was built.

---

## What's in This Repository

```
bedrock-framework/
├── README.md                    # You are here
├── CONTRIBUTING.md              # How to contribute improvements
├── CLAUDE.md.starter            # Starter CLAUDE.md with core framework rules
│
├── process/                     # Detailed workflow documentation
│   ├── overview.md
│   ├── phase-1-mock-up.md
│   ├── phase-2-spec-creation.md
│   └── phase-3-execution.md
│
├── prompts/                     # Reusable prompt templates
│   ├── README.md
│   ├── start-convo.md
│   ├── write-spec.md
│   ├── write-plan.md
│   ├── implementation-guard-rails.md
│   └── document-work.md
│
├── documentation-structure/     # Template folder structure
│   ├── README.md
│   └── template/
│
└── claude-md-guide/             # How to write effective CLAUDE.md
    ├── README.md
    ├── principles.md
    ├── common-sections.md
    └── examples/
```

---

## Quick Start

1. **Copy the documentation structure** into your project:
   ```bash
   cp -r documentation-structure/template/ ./Documentation/
   ```

2. **Copy and customize CLAUDE.md.starter**:
   ```bash
   cp CLAUDE.md.starter ./CLAUDE.md
   # Edit CLAUDE.md to add your project-specific rules
   ```

3. **Copy the prompts folder** for easy access:
   ```bash
   cp -r prompts/ ./prompts/
   ```

4. **Follow the 3-phase workflow** starting with Phase 1 for your first feature.

---

## Prerequisites

- **Claude Code CLI** installed and configured
- **Claude.ai** access (for Phase 1 PRD creation)
- **An AI image generation tool** (for Phase 1 mockups) — Google AI Studio, Midjourney, etc.
- Familiarity with basic Claude Code usage

---

## The Research Sub-Agent Pattern

A key technique in this framework is spawning multiple **research-specialist sub-agents** in parallel before implementation.

Instead of pasting your entire specification into the conversation (which consumes context), you instruct Claude Code to launch research agents that read specific documentation files and report back summaries. This gives Claude Code the context it needs while preserving conversation space.

Example instruction:
```
Use the research-specialist sub-agent (multiple times in parallel) to research:
1. The Master Overview
2. The specification for this feature
3. Existing code that this feature will interact with

Do not make any changes yet. Just research and confirm your understanding.
```

This pattern is built into the prompts provided in this framework.

---

## Contributing

This framework is meant to evolve through community input. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit improvements.

---

## License

MIT License — Use freely, contribute back if you improve it.
