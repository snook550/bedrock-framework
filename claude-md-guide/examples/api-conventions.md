# Example: API Conventions

This example shows how to write rules for API conventions. The specific conventions will vary based on your tech stack.

---

## The Pattern

API convention rules should:
1. State the convention clearly
2. Show correct and incorrect examples
3. Explain where the convention applies
4. Include an enforcement checklist

---

## Example: snake_case Convention

```markdown
## ⚠️ CRITICAL: API Field Naming (snake_case)

**This rule is ABSOLUTE. Violations cause runtime bugs.**

### The Rule

All API request and response fields use **snake_case**.

- Backend sends: `{ user_id: "abc", created_at: "2024-01-01" }`
- Frontend types define: `user_id`, `created_at`
- Components access: `data.user_id`, `data.created_at`

### Why This Matters

Our backend (Python/Django) uses snake_case natively. Rather than transform data at boundaries (which introduces bugs), the entire stack uses snake_case for API data.

### DO NOT Transform API Responses

**CORRECT — Return data as-is:**
```typescript
async function getUser(id: string): Promise<User> {
  const response = await api.get(`/users/${id}`);
  return response.data;  // snake_case fields preserved
}
```

**WRONG — Do NOT do this:**
```typescript
async function getUser(id: string): Promise<User> {
  const response = await api.get(`/users/${id}`);
  return toCamelCase(response.data);  // NEVER transform responses
}
```

### Enforcement Checklist

Before completing ANY API-related work:

- [ ] Response data returned as-is (no case transformation)
- [ ] TypeScript types use snake_case field names
- [ ] Components access data using snake_case
- [ ] Only use case transformation for outgoing request bodies if needed
```

---

## Example: camelCase Convention

```markdown
## API Field Naming (camelCase)

### The Rule

All API request and response fields use **camelCase**.

- Backend sends: `{ userId: "abc", createdAt: "2024-01-01" }`
- Frontend types define: `userId`, `createdAt`
- Components access: `data.userId`, `data.createdAt`

### Transformation at Boundaries

When the backend uses different conventions (e.g., snake_case from Python), transform at the API service layer:

```typescript
async function getUser(id: string): Promise<User> {
  const response = await api.get(`/users/${id}`);
  return toCamelCase(response.data);  // Transform once at boundary
}
```

**Key rule:** Transform ONCE at the API layer. The rest of the frontend always uses camelCase.

### Enforcement Checklist

Before completing ANY API-related work:

- [ ] API services transform responses to camelCase
- [ ] TypeScript types use camelCase field names
- [ ] Components access data using camelCase
- [ ] Outgoing requests transformed to backend convention
```

---

## Example: Error Response Format

```markdown
## API Error Response Format

All API errors must follow this structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error message",
    "details": {
      "field_name": ["Specific error for this field"]
    }
  }
}
```

### Error Codes

Use standard error codes:
- `VALIDATION_ERROR` — Request data failed validation
- `NOT_FOUND` — Requested resource doesn't exist
- `UNAUTHORIZED` — Authentication required
- `FORBIDDEN` — Authenticated but not authorized
- `CONFLICT` — Operation conflicts with current state
- `INTERNAL_ERROR` — Server-side failure

### Frontend Error Handling

```typescript
try {
  await api.post('/users', data);
} catch (error) {
  if (error.response?.data?.error) {
    const { code, message, details } = error.response.data.error;
    // Handle structured error
  } else {
    // Handle unexpected error
  }
}
```
```

---

## Choosing Your Conventions

There's no universally "correct" convention. What matters is:

1. **Consistency** — Pick one approach and apply it everywhere
2. **Documentation** — Make the convention explicit
3. **Enforcement** — Include checklists and examples

Choose conventions that match your team's preferences and tech stack.
