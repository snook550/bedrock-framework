# Principles for Effective CLAUDE.md Rules

These principles will help you write CLAUDE.md rules that actually work.

---

## Principle 1: Be Specific, Not General

**Bad:**
> "Write clean code."

**Good:**
> "Functions must do one thing. If a function name requires 'and' to describe what it does, split it into two functions."

**Bad:**
> "Use proper error handling."

**Good:**
> "All API calls must be wrapped in try-catch. Caught errors must be logged with context (function name, parameters). User-facing error messages must never expose internal details."

General rules are open to interpretation. Specific rules leave no room for ambiguity.

---

## Principle 2: Show the Wrong Way

Showing what NOT to do is often clearer than describing what TO do.

**Example:**
```markdown
## Component Props

**WRONG — Do NOT do this:**
```typescript
// Prop drilling through intermediate components
<Parent data={data}>
  <Child data={data}>
    <GrandChild data={data} />  // Finally uses it
  </Child>
</Parent>
```

**CORRECT — Do this instead:**
```typescript
// Components subscribe directly to store
const GrandChild = () => {
  const data = useStore((state) => state.data);
  return <View>{data}</View>;
};
```
```

Bad examples make the rule concrete and memorable.

---

## Principle 3: Explain the Why

Rules without reasoning feel arbitrary and are easier to dismiss.

**Without why:**
> "Never call services from other services."

**With why:**
> "Never call services from other services. Cross-service coordination belongs in the Orchestrator layer. This prevents circular dependencies and keeps the call graph predictable."

When Claude Code understands the reason, it can apply the spirit of the rule in edge cases you didn't anticipate.

---

## Principle 4: Make Rules Verifiable

Rules should be checkable, not subjective.

**Unverifiable:**
> "Code should be well-organized."

**Verifiable:**
> "Files must not exceed 350 lines. Functions must not exceed 50 lines. If either limit is reached, refactor into smaller units."

**Unverifiable:**
> "Use appropriate abstraction."

**Verifiable:**
> "Do not create helper functions for code used only once. Do not create abstractions until the same pattern appears in three places."

If you can't objectively verify whether a rule was followed, Claude Code can rationalize exceptions.

---

## Principle 5: Cover the Common Mistakes

Think about what has gone wrong in the past. Turn each mistake into a rule.

Common patterns:
- Claude Code added features you didn't ask for → Scope management rules
- Claude Code used the wrong API patterns → API convention rules
- Claude Code put logic in the wrong layer → Architecture rules
- Claude Code duplicated existing code → "Check for existing patterns" rules

Your CLAUDE.md should be a living document. Every time you correct Claude Code, ask: "Could a rule have prevented this?"

---

## Principle 6: Use Checklists

End each major section with a verification checklist. This makes compliance explicit.

**Example:**
```markdown
## API Conventions Checklist

Before completing ANY API-related work, verify:

- [ ] Response data returned as-is (no case transformation)
- [ ] Request bodies use correct case transformation where needed
- [ ] Error responses follow standard format
- [ ] All endpoints documented in API reference
```

Checklists make rules actionable and easy to audit.

---

## Principle 7: Group Related Rules

Organize rules into coherent sections. Don't scatter related rules throughout the document.

**Poor organization:**
- "Use camelCase for variables"
- "Database tables use snake_case"
- "Never use `any` type"
- "API responses use snake_case"
- "Component names use PascalCase"

**Better organization:**
```markdown
## Naming Conventions

### Code Naming
- Variables and functions: camelCase
- Components and classes: PascalCase
- Constants: SCREAMING_SNAKE_CASE

### Data Naming
- Database tables and columns: snake_case
- API request/response fields: snake_case
```

Grouped rules are easier to find and maintain.

---

## Principle 8: Prioritize Critical Rules

Not all rules are equally important. Make critical rules visually prominent.

**Example:**
```markdown
## ⚠️ CRITICAL: API Field Naming (VIOLATIONS CAUSE RUNTIME BUGS)

[Important rule content]

---

## Code Style Preferences

[Less critical content]
```

Use emphasis (bold, headers, warning symbols) to signal what absolutely must not be violated.

---

## Principle 9: Include Examples for Complex Rules

For rules that involve code patterns, show complete examples.

**Without example:**
> "Use the repository pattern for database access."

**With example:**
```markdown
## Repository Pattern

All database queries go through repository classes.

**Example:**
```python
# repositories/user_repository.py
class UserRepository:
    def get_by_id(self, user_id: str) -> User:
        return User.objects.select_related('profile').get(id=user_id)

    def get_active_users(self) -> QuerySet[User]:
        return User.objects.filter(is_active=True)
```

Services call repositories, never make direct ORM queries:

```python
# services/user_service.py
class UserService:
    def __init__(self, user_repo: UserRepository):
        self.user_repo = user_repo

    def get_user(self, user_id: str) -> User:
        return self.user_repo.get_by_id(user_id)
```
```

Examples eliminate ambiguity about what the rule means in practice.

---

## Principle 10: Keep It Maintainable

A 2000-line CLAUDE.md becomes impossible to maintain. Some strategies:

1. **Split into sections** — Use clear headers to organize
2. **Remove obsolete rules** — Delete rules that no longer apply
3. **Consolidate redundant rules** — Merge rules that say the same thing
4. **Reference external docs** — For complex topics, reference detailed documentation rather than duplicating it

Your CLAUDE.md should be comprehensive but not bloated.
