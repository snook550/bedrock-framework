# Prompts

This folder contains reusable prompt templates for each phase of the Bedrock Framework.

---

## Prompt Index

| Prompt | Phase | Purpose |
|--------|-------|---------|
| `start-convo.md` | Phase 3 | Context loading at the start of each implementation session |
| `write-spec.md` | Phase 2 | Extract requirements through structured Q&A |
| `write-plan.md` | Phase 2 | Transform spec into phase-based implementation plan |
| `implementation-guard-rails.md` | Phase 3 | Research-first, propose-before-implement discipline |
| `document-work.md` | Phase 3 | Post-phase documentation and commits |

---

## How to Use These Prompts

### Customization

Each prompt contains `[PLACEHOLDER]` markers that you should replace with your project-specific paths and information. Common placeholders:

- `[PROJECT_ROOT]` — Your project root directory
- `[FEATURE_NAME]` — The feature you're building
- `[SPEC_PATH]` — Path to the specification document
- `[PLAN_PATH]` — Path to the implementation plan
- `[PHASE_NUMBER]` — The phase you're working on

### Workflow Integration

**Phase 2 (Spec Creation):**
1. Start with `write-spec.md` to create the specification
2. Follow with `write-plan.md` to create the implementation plan

**Phase 3 (Execution):**
1. Customize `start-convo.md` before each phase
2. Use `implementation-guard-rails.md` for complex changes requiring proposal approval
3. End each phase with `document-work.md`

---

## Prompt Philosophy

These prompts are designed to:

1. **Front-load research** — Claude Code researches before writing code
2. **Enforce scope** — Every prompt emphasizes "only what was requested"
3. **Ensure documentation** — Every phase ends with written artifacts
4. **Leverage sub-agents** — Research is delegated to parallel sub-agents to preserve context

---

## Modifying Prompts

Feel free to customize these prompts for your workflow. Common modifications:

- Adding project-specific documentation paths
- Adjusting the research areas for your codebase structure
- Adding project-specific constraints or patterns to follow

When you find improvements, consider contributing them back to the framework.
