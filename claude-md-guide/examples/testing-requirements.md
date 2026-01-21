# Example: Testing Requirements

This example shows how to write rules for testing. Specific tools and patterns will vary based on your tech stack.

---

## The Pattern

Testing rules should:
1. Define what must be tested
2. Define what doesn't need tests
3. Specify testing patterns and conventions
4. Include examples of good tests

---

## Example: Backend Testing Rules

```markdown
## Backend Testing Requirements

### What Must Have Tests

1. **All API endpoints** — Request/response validation, error cases
2. **All service methods** — Business logic with various inputs
3. **All calculation functions** — Edge cases, boundary conditions
4. **Database queries** — Ensure correct data retrieval

### What Doesn't Need Tests

1. **Direct ORM wrappers** — Simple pass-through to framework
2. **Configuration files** — Static values
3. **Type definitions** — TypeScript/Pydantic handle this

### Test File Location

Tests live next to the code they test:

```
services/
├── user_service.py
├── user_service_test.py
├── order_service.py
└── order_service_test.py
```

### Test Naming

```python
# Test file: {module}_test.py
# Test class: Test{ClassName}
# Test method: test_{method_name}_{scenario}

class TestUserService:
    def test_create_user_with_valid_data(self):
        ...

    def test_create_user_with_invalid_email_raises_error(self):
        ...
```

### Test Structure (Arrange-Act-Assert)

```python
def test_calculate_total_with_discount(self):
    # Arrange
    items = [Item(price=100), Item(price=50)]
    discount = 0.10

    # Act
    result = calculate_total(items, discount)

    # Assert
    assert result == 135  # (100 + 50) * 0.90
```

### Integration Tests

Integration tests use real database connections:

```python
@pytest.mark.integration
class TestUserServiceIntegration:
    def test_create_user_persists_to_database(self, db_session):
        service = UserService(db_session)
        user = service.create_user(email="test@example.com")

        # Verify actually persisted
        saved_user = db_session.query(User).filter_by(id=user.id).first()
        assert saved_user is not None
```

Run integration tests separately: `pytest -m integration`
```

---

## Example: Frontend Testing Rules

```markdown
## Frontend Testing Requirements

### What Must Have Tests

1. **Components with logic** — Conditional rendering, event handlers
2. **Custom hooks** — All return values and side effects
3. **Utility functions** — All paths and edge cases
4. **Store selectors** — Derivation logic

### What Doesn't Need Tests

1. **Pure presentational components** — Just render props, no logic
2. **Direct store subscriptions** — Framework handles this
3. **Simple prop passing** — No transformation logic

### Test File Location

```
components/
├── UserCard/
│   ├── UserCard.tsx
│   ├── UserCard.test.tsx
│   └── index.ts
```

### Component Testing

```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import { UserCard } from './UserCard';

describe('UserCard', () => {
  it('displays user name', () => {
    render(<UserCard user={{ name: 'John' }} />);
    expect(screen.getByText('John')).toBeInTheDocument();
  });

  it('calls onEdit when edit button clicked', () => {
    const onEdit = jest.fn();
    render(<UserCard user={{ name: 'John' }} onEdit={onEdit} />);

    fireEvent.click(screen.getByRole('button', { name: /edit/i }));

    expect(onEdit).toHaveBeenCalledTimes(1);
  });
});
```

### Hook Testing

```typescript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('increments count', () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });
});
```

### Mocking

**Mock external dependencies, not internal logic:**

```typescript
// CORRECT — Mock API layer
jest.mock('../api/userApi', () => ({
  getUser: jest.fn().mockResolvedValue({ id: 1, name: 'Test' }),
}));

// WRONG — Mock internal implementation details
jest.mock('../components/UserCard', () => ...);
```
```

---

## Example: Test Coverage Rules

```markdown
## Test Coverage Requirements

### Minimum Coverage

- **Overall:** 80% line coverage
- **Business logic:** 95% line coverage
- **API endpoints:** 100% endpoint coverage

### Running Coverage

```bash
# Backend
pytest --cov=src --cov-report=html

# Frontend
npm test -- --coverage
```

### Coverage Exceptions

Some code is excluded from coverage requirements:

```python
# pragma: no cover - for code that can't be reasonably tested
if __name__ == "__main__":  # pragma: no cover
    main()
```

Document WHY code is excluded, not just that it is.

### CI Enforcement

Pull requests must maintain or improve coverage. Coverage drops block merge.
```

---

## Adapting for Your Project

1. Define clear boundaries (what needs tests vs what doesn't)
2. Specify naming and organization conventions
3. Show examples of well-structured tests
4. Set coverage expectations appropriate for your project
