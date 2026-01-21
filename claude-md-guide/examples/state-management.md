# Example: State Management Rules

This example shows how to write rules for state management. The specific approach will vary based on your framework choice.

---

## The Pattern

State management rules should:
1. Specify what tool/pattern to use
2. Define what belongs in shared state vs local state
3. Prohibit anti-patterns explicitly
4. Show correct patterns with examples

---

## Example: Zustand Rules

```markdown
## State Management with Zustand

### What Goes in Stores

**USE STORES for:**
- Data shared across multiple components
- Data that persists across navigation
- Server-fetched data (API responses)
- User preferences and settings

**USE LOCAL STATE for:**
- UI-only state (modals open/closed, form input values)
- State used by only one component
- Ephemeral state that resets on unmount

### Store Organization

One store per domain:
- `userStore` — User profile, settings, authentication state
- `dataStore` — Main application data
- `uiStore` — Global UI state (theme, notifications)

All stores live in `src/stores/` and are exported from `src/stores/index.ts`.

### Selector Usage

**ALWAYS select only what you need:**

```typescript
// CORRECT — Minimal selection
const userName = useUserStore((state) => state.user?.name);

// WRONG — Selecting entire store
const store = useUserStore();  // Re-renders on ANY store change
```

### No Prop Drilling

**FORBIDDEN:**
```typescript
// Parent passes data through Child that doesn't use it
<Parent data={data}>
  <Child data={data}>
    <GrandChild data={data} />  // Only this component uses it
  </Child>
</Parent>
```

**REQUIRED:**
```typescript
// Components subscribe directly to store
const GrandChild = () => {
  const data = useStore((state) => state.data);
  return <View>{data}</View>;
};
```

### When to Use Props vs Store

**Use PROPS for:**
- Instance-specific data (`<Card title="Specific Title" />`)
- Callbacks (`onPress`, `onChange`)
- Configuration that varies per usage (`variant="primary"`)

**Use STORE for:**
- Shared application state
- Data needed by unrelated components
- Anything requiring more than 1 level of prop passing
```

---

## Example: Redux Toolkit Rules

```markdown
## State Management with Redux Toolkit

### Slice Organization

One slice per feature domain:
- `userSlice` — User-related state
- `postsSlice` — Posts and comments
- `uiSlice` — Global UI state

All slices in `src/store/slices/`.

### Selector Usage

**ALWAYS use selectors:**

```typescript
// CORRECT — Memoized selector
export const selectActiveUser = (state: RootState) => state.user.activeUser;

// Component usage
const user = useSelector(selectActiveUser);
```

**NEVER access state directly:**

```typescript
// WRONG — Direct state access
const user = useSelector((state) => state.user.activeUser);  // No memoization
```

### Async Actions

Use createAsyncThunk for all API calls:

```typescript
export const fetchUser = createAsyncThunk(
  'user/fetchUser',
  async (userId: string) => {
    const response = await api.getUser(userId);
    return response.data;
  }
);
```

Handle loading/error states in extraReducers, not in components.
```

---

## Example: React Context Rules

```markdown
## State Management with Context

### When to Use Context

Context is appropriate for:
- Theme data
- Localization
- Authentication status
- Data that rarely changes

**DO NOT use Context for:**
- Frequently changing data (causes unnecessary re-renders)
- Large data structures
- Data needed by only a few components

### Context Structure

```typescript
// contexts/ThemeContext.tsx
const ThemeContext = createContext<ThemeContextValue | null>(null);

export const ThemeProvider: React.FC<PropsWithChildren> = ({ children }) => {
  const [theme, setTheme] = useState<Theme>('light');

  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
};
```

### Performance Considerations

**ALWAYS memoize context values:**

```typescript
// CORRECT
const value = useMemo(() => ({ data, setData }), [data]);

// WRONG — Creates new object every render
<Context.Provider value={{ data, setData }}>
```

**Split contexts** when data has different update frequencies:

```typescript
// WRONG — UserData changes often, Settings rarely
<UserContext.Provider value={{ user, settings }}>

// CORRECT — Separate contexts
<UserContext.Provider value={user}>
  <SettingsContext.Provider value={settings}>
```
```

---

## Adapting for Your Project

1. Choose the state management approach that fits your project
2. Define clear boundaries (what goes where)
3. Show explicit anti-patterns to avoid
4. Include examples for common scenarios
