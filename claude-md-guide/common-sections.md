# Common CLAUDE.md Sections

Most projects benefit from having rules in these categories. Not every section will apply to every project.

---

## 1. Scope Management

**What it covers:** Preventing Claude Code from adding unrequested features.

**Why it matters:** Without explicit constraints, Claude Code tends to add "helpful" features, refactor nearby code, or improve things that weren't asked for. This creates scope creep and maintenance burden.

**Key rules to include:**
- Only build what was explicitly requested
- Ask for clarification when requirements are ambiguous
- Do less rather than more when in doubt
- No "nice to have" additions without permission

See `CLAUDE.md.starter` for battle-tested scope management rules.

---

## 2. Research Protocol

**What it covers:** How Claude Code should gather context before making changes.

**Why it matters:** Claude Code that codes before understanding makes poor decisions. Front-loading research improves output quality.

**Key rules to include:**
- Research codebase patterns before writing code
- Find and match existing patterns
- Read files before modifying them
- Research external libraries before using them

---

## 3. Tech Stack Conventions

**What it covers:** Patterns specific to your technology choices.

**Why it matters:** Every tech stack has conventions. Explicit rules ensure consistency.

**Examples by stack:**

**React/TypeScript:**
- State management approach (Redux, Zustand, Context)
- Component structure (functional vs class, hooks patterns)
- Styling approach (CSS modules, styled-components, Tailwind)

**Python/Django:**
- ORM usage patterns
- View structure (function-based vs class-based)
- Serializer conventions

**Node/Express:**
- Middleware patterns
- Error handling conventions
- Request validation approach

**Mobile (React Native/Flutter):**
- Navigation patterns
- Platform-specific code handling
- Performance considerations

---

## 4. API Conventions

**What it covers:** How API requests and responses should be structured.

**Why it matters:** Inconsistent APIs cause bugs and confusion.

**Key rules to include:**
- Field naming convention (snake_case vs camelCase)
- Response envelope structure
- Error response format
- Authentication header patterns
- Pagination conventions

---

## 5. Architecture Rules

**What it covers:** Where different types of code should live.

**Why it matters:** Without clear boundaries, logic ends up in the wrong places, making code hard to maintain and test.

**Key rules to include:**
- Layer definitions (what each layer does)
- Dependency rules (what can import what)
- What NOT to put in each layer
- How cross-cutting concerns are handled

**Example:**
```markdown
## Architecture Layers

**API Layer** (`/api/`): HTTP handling only. Parse request, call service, format response.
**Service Layer** (`/services/`): Business logic. No HTTP concepts, no direct DB queries.
**Repository Layer** (`/repositories/`): Database queries. Return domain objects.

**Forbidden:**
- API layer making direct database queries
- Service calling another service (use orchestration layer)
- Repository containing business logic
```

---

## 6. Code Quality Standards

**What it covers:** Linting, testing, and code style requirements.

**Why it matters:** Consistent code is easier to read and maintain.

**Key rules to include:**
- TypeScript strictness level
- Required test coverage
- Naming conventions
- File length limits
- Function complexity limits

---

## 7. File Organization

**What it covers:** Where files should be created and how they should be named.

**Why it matters:** Predictable file locations make navigation easier.

**Key rules to include:**
- Directory structure overview
- Naming conventions for files
- Where new features should go
- Index file / barrel export conventions

---

## 8. Testing Requirements

**What it covers:** What needs to be tested and how.

**Why it matters:** Inconsistent testing leads to gaps and flaky tests.

**Key rules to include:**
- What must have tests (APIs, business logic, components)
- What doesn't need tests (simple getters, framework code)
- Mocking conventions
- Test file location and naming

---

## 9. Documentation Requirements

**What it covers:** What documentation is expected for code changes.

**Why it matters:** Code without documentation becomes mysterious over time.

**Key rules to include:**
- When comments are required
- When comments should be avoided (self-documenting code)
- README requirements for new features
- API documentation requirements

---

## 10. Security Considerations

**What it covers:** Security-related coding rules.

**Why it matters:** Security mistakes can be catastrophic.

**Key rules to include:**
- Input validation requirements
- Authentication/authorization patterns
- Sensitive data handling
- OWASP top 10 awareness

---

## 11. External Services

**What it covers:** How to interact with external APIs and services.

**Why it matters:** External service interactions often have specific requirements.

**Key rules to include:**
- API key handling
- Rate limiting considerations
- Error handling for external failures
- Retry/timeout patterns

---

## Choosing What to Include

You don't need all these sections. Start with:

1. **Scope Management** — Essential for controlling what gets built
2. **Research Protocol** — Essential for quality output
3. **Tech Stack Conventions** — Essential for consistency

Add other sections as you encounter problems that rules could prevent.
