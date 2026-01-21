# Example: Scope Management Rules

This example shows how to write effective scope management rules. These rules are largely tech-stack agnostic and can be adapted to any project.

---

## The Pattern

Scope management rules should:
1. State what NOT to do (negative constraints)
2. Provide concrete examples of violations
3. Explain consequences of violations
4. Include a pre-work checklist

---

## Example Rules

```markdown
## ⚠️ CRITICAL: SCOPE MANAGEMENT RULES ⚠️

**READ THIS FIRST — THESE RULES ARE ABSOLUTE AND NON-NEGOTIABLE**

### ONLY Build What Is Explicitly Requested

1. **DO NOT add features, functionality, or UI elements that were not explicitly requested**
   - No "helpful" additions
   - No "nice to have" features
   - No visual enhancements unless asked for
   - No badges, indicators, or decorative elements without permission

2. **NEVER assume features are needed**
   - Do not implement status indicators without explicit request
   - Do not add "helpful" visual feedback unless specifically asked
   - Do not create additional props, states, or logic beyond the exact requirement

3. **ALWAYS confirm scope before writing ANY code**
   - Ask clarifying questions about scope BEFORE starting
   - If you think something "might be useful," ASK FIRST
   - Present options and let the user choose — don't choose for them
   - When in doubt, do LESS rather than more

4. **If a task could be interpreted multiple ways:**
   - Stop and ask for clarification
   - Present the different interpretations
   - Wait for explicit confirmation
   - Do NOT pick an interpretation and proceed

### Example Violations

**User asks for:** "Create a user profile card"

**WRONG — Scope creep:**
- Adding a "verified" badge
- Adding social media links
- Adding edit functionality
- Adding animation effects
- Adding loading skeleton

**CORRECT — Minimal implementation:**
- Profile card with requested fields only
- No additional features

### Consequences of Scope Violations

When scope is violated:
- Extra code must be deleted
- Bug documentation must be created
- Project is delayed
- Trust is eroded

### Pre-Work Checklist

Before every code change, ask yourself:

- [ ] Did the user EXPLICITLY request this exact feature?
- [ ] Am I adding anything beyond the stated requirement?
- [ ] Have I confirmed the scope with the user?
- [ ] Is this the MINIMUM implementation that satisfies the request?

**If you answer NO to any question, STOP and ask for clarification.**
```

---

## Why This Works

1. **Strong language** ("ABSOLUTE", "NON-NEGOTIABLE") signals importance
2. **Concrete examples** show exactly what violations look like
3. **Consequences** explain why the rules matter
4. **Checklist** makes compliance explicit and auditable

---

## Adapting for Your Project

This example can be used almost verbatim. You might want to add:

- Project-specific examples of common scope creep patterns you've seen
- References to how scope changes should be requested (e.g., "create a new issue")
- Any exceptions where proactive additions are acceptable
