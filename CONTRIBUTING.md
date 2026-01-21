# Contributing to Bedrock Framework

This framework is meant to evolve through community input. Improvements, clarifications, and new examples are welcome.

---

## Ways to Contribute

### 1. Improve Existing Documentation

If something is unclear or could be explained better:
- Open an issue describing the confusion
- Or submit a PR with improved wording

### 2. Add Examples

The `claude-md-guide/examples/` folder can always use more examples:
- Different tech stack patterns (Vue, Angular, Swift, Kotlin, etc.)
- Different architecture patterns
- Real-world CLAUDE.md snippets that worked well

### 3. Share Prompts

If you've developed prompts that work well for specific scenarios:
- Debugging prompts
- Refactoring prompts
- Code review prompts

### 4. Report Issues

If something in the framework doesn't work as expected:
- Open an issue with details
- Include what you tried and what happened

---

## Contribution Guidelines

### Keep It Generic

This framework is intentionally tech-stack agnostic. Contributions should:
- Work across different technologies when possible
- Clearly mark tech-specific content as examples, not requirements
- Avoid prescribing specific tools (e.g., "use Redux" vs "choose a state management approach")

### Maintain the Philosophy

Contributions should align with the core philosophy:
- Documentation-first development
- Context engineering over prompt engineering
- Fresh conversations per phase
- Research before implementation

### Be Concise

The framework should be comprehensive but not bloated. Contributions should:
- Add value without excessive verbosity
- Consolidate related information
- Remove redundancy

---

## Pull Request Process

1. **Fork the repository**

2. **Create a branch** for your changes:
   ```bash
   git checkout -b improve-api-examples
   ```

3. **Make your changes**

4. **Test your changes** by using them in a real project if possible

5. **Submit a PR** with:
   - Clear description of what changed
   - Why the change improves the framework
   - Any relevant context

---

## What Makes a Good Contribution

### Good: Clarifying Ambiguity

"The write-spec prompt didn't explain what to do if Claude Code asks about features outside my PRD scope. I added a section on handling scope expansion requests."

### Good: Adding Examples

"I use Go/Gin for my backend. I added an example for API conventions in a Go context to complement the existing Python/TypeScript examples."

### Good: Fixing Errors

"The process documentation referenced a prompt file that doesn't exist. Fixed the path."

### Less Helpful: Opinionated Changes

"I changed the CLAUDE.md.starter to require 100% test coverage because that's best practice."

(This is opinionated — the framework should let users decide their own standards.)

---

## Questions?

Open an issue with your question. Community discussion helps improve the framework for everyone.
