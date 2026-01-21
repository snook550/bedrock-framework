# How to Write an Effective CLAUDE.md

Your CLAUDE.md file is the instruction manual Claude Code reads before working on your project. A well-written CLAUDE.md dramatically improves the quality and consistency of Claude Code's output.

---

## Why CLAUDE.md Matters

Without a CLAUDE.md file, Claude Code makes assumptions about:
- How your code should be structured
- What patterns to follow
- What conventions to use
- What to do in ambiguous situations

These assumptions may not match your preferences. The result is inconsistent code that requires manual cleanup.

With a strong CLAUDE.md, you tell Claude Code exactly what you expect. It becomes a force multiplier rather than a source of rework.

---

## The Key Insight: Be Opinionated

**A vague CLAUDE.md is almost as bad as no CLAUDE.md.**

Don't write:
> "Use consistent naming conventions."

Write:
> "Use camelCase for variables and functions. Use PascalCase for components and classes. Use SCREAMING_SNAKE_CASE for constants. Use snake_case for database fields."

Don't write:
> "Follow best practices for state management."

Write:
> "Use Zustand stores for all shared state. Never prop-drill more than one level. Components must subscribe directly to the store data they need."

The more specific your rules, the more consistent the output.

---

## Structure of a Good CLAUDE.md

A comprehensive CLAUDE.md typically includes:

1. **Scope Management Rules** — What NOT to build (see `CLAUDE.md.starter` for battle-tested rules)
2. **Research Protocol** — How to gather context before coding
3. **Tech Stack Conventions** — Patterns specific to your technology choices
4. **Architecture Rules** — Layer separation, dependency rules, forbidden patterns
5. **Code Quality Standards** — Linting, testing, naming conventions
6. **File Organization** — Where things go
7. **Enforcement Checklists** — Verification before submitting work

---

## What's in This Guide

- [principles.md](principles.md) — Core principles for writing effective rules
- [common-sections.md](common-sections.md) — Sections most CLAUDE.md files should have
- [examples/](examples/) — Example snippets for different rule types

---

## Getting Started

1. Start with `CLAUDE.md.starter` from the Bedrock Framework
2. Read the principles in this guide
3. Add project-specific sections based on `common-sections.md`
4. Reference examples as templates for your rules
5. Iterate as you discover what needs to be explicit

Your CLAUDE.md will grow over time. Every time Claude Code does something you don't like, consider whether a CLAUDE.md rule would prevent it in the future.
