# Refactoring Patterns

This document demonstrates common refactoring patterns used by the Component Refactorer skill.

## Pattern 1: Component Splitting

### Before: Complex Component (Score: 35)

```tsx
// Dashboard.tsx - 187 lines, complexity 35
export default function Dashboard({ userId, workspaceId, permissions }: Props) {
  const [widgets, setWidgets] = useState([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(null)
  const [selectedWidget, setSelectedWidget] = useState(null)
  const [editMode, setEditMode] = useState(false)

  useEffect(() => {
    loadWidgets()
  }, [userId])

  const loadWidgets = async () => {
    setLoading(true)
    try {
      const data = await fetchWidgets(userId, workspaceId)
      setWidgets(data)
    } catch (err) {
      setError('Failed to load widgets')
    } finally {
      setLoading(false)
    }
  }

  const handleWidgetUpdate = async (id, updates) => {
    // Complex update logic
  }

  const handleWidgetDelete = async (id) => {
    // Complex delete logic
  }

  if (loading) return <LoadingSpinner />
  if (error) return <ErrorMessage error={error} />

  return (
    <div>
      <div className="sidebar">
        {/* Sidebar content */}
      </div>
      <div className="main">
        {/* Widget grid */}
      </div>
      {editMode && <EditPanel />}
    </div>
  )
}
```

### After: Three Focused Components

```tsx
// Dashboard.tsx - 45 lines, complexity 8
export default function Dashboard({ userId, workspaceId, permissions }: Props) {
  return (
    <DashboardLayout>
      <DashboardSidebar />
      <WidgetManager
        userId={userId}
        workspaceId={workspaceId}
        permissions={permissions}
      />
    </DashboardLayout>
  )
}

// WidgetManager.tsx - 68 lines, complexity 12
export default function WidgetManager({ userId, workspaceId, permissions }: Props) {
  const { widgets, loading, error, updateWidget, deleteWidget } = useWidgets(userId, workspaceId)

  if (loading) return <WidgetSkeleton />
  if (error) return <ErrorMessage error={error} />

  return (
    <WidgetGrid
      widgets={widgets}
      onUpdate={updateWidget}
      onDelete={deleteWidget}
      permissions={permissions}
    />
  )
}

// hooks/useWidgets.ts - 52 lines, extracted hook
export function useWidgets(userId: string, workspaceId: string) {
  const [widgets, setWidgets] = useState<Widget[]>([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    loadWidgets()
  }, [userId, workspaceId])

  const loadWidgets = async () => {
    setLoading(true)
    try {
      const data = await fetchWidgets(userId, workspaceId)
      setWidgets(data)
    } catch (err) {
      setError('Failed to load widgets')
    } finally {
      setLoading(false)
    }
  }

  const updateWidget = async (id: string, updates: Partial<Widget>) => {
    try {
      await apiUpdateWidget(id, updates)
      setWidgets(prev => prev.map(w => w.id === id ? { ...w, ...updates } : w))
    } catch (err) {
      setError('Failed to update widget')
    }
  }

  const deleteWidget = async (id: string) => {
    try {
      await apiDeleteWidget(id)
      setWidgets(prev => prev.filter(w => w.id !== id))
    } catch (err) {
      setError('Failed to delete widget')
    }
  }

  return { widgets, loading, error, updateWidget, deleteWidget }
}
```

**Improvements:**
- Complexity: 35 → 8 (main), 12 (manager), 15 (hook)
- Reusability: useWidgets can be used in other components
- Testability: Each piece can be tested independently
- Maintainability: Clear separation of concerns

---

## Pattern 2: Adding Error Handling

### Before: No Error Handling

```tsx
export default function UserProfile({ userId }: Props) {
  const [user, setUser] = useState(null)

  useEffect(() => {
    async function loadUser() {
      const data = await fetchUser(userId) // No try-catch
      setUser(data)
    }
    loadUser()
  }, [userId])

  return <div>{user?.name}</div>
}
```

### After: Comprehensive Error Handling

```tsx
export default function UserProfile({ userId }: Props) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    async function loadUser() {
      setLoading(true)
      setError(null)

      try {
        const data = await fetchUser(userId)
        setUser(data)
      } catch (err) {
        const message = err instanceof Error ? err.message : 'Failed to load user'
        setError(message)
        logger.error('UserProfile: Failed to load user', { userId, error: err })
      } finally {
        setLoading(false)
      }
    }

    loadUser()
  }, [userId])

  if (loading) return <Skeleton />
  if (error) return <ErrorMessage error={error} onRetry={() => loadUser()} />
  if (!user) return null

  return <div>{user.name}</div>
}
```

**Improvements:**
- ✅ Try-catch block added
- ✅ Loading state management
- ✅ Error state management
- ✅ Error logging
- ✅ Retry functionality
- ✅ Type safety

---

## Pattern 3: Fixing Prop Drilling

### Before: Prop Drilling (4 levels deep)

```tsx
// App.tsx
function App() {
  const [user, setUser] = useState(null)
  return <Dashboard user={user} onUserUpdate={setUser} />
}

// Dashboard.tsx
function Dashboard({ user, onUserUpdate }) {
  return <Sidebar user={user} onUserUpdate={onUserUpdate} />
}

// Sidebar.tsx
function Sidebar({ user, onUserUpdate }) {
  return <UserMenu user={user} onUserUpdate={onUserUpdate} />
}

// UserMenu.tsx
function UserMenu({ user, onUserUpdate }) {
  return <UserProfile user={user} onUserUpdate={onUserUpdate} />
}

// UserProfile.tsx
function UserProfile({ user, onUserUpdate }) {
  return <button onClick={() => onUserUpdate(newUser)}>{user.name}</button>
}
```

### After: Context API

```tsx
// context/UserContext.tsx
interface UserContextType {
  user: User | null
  updateUser: (user: User) => void
  loading: boolean
}

const UserContext = createContext<UserContextType | undefined>(undefined)

export function UserProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(false)

  const updateUser = useCallback((newUser: User) => {
    setLoading(true)
    // Update logic
    setUser(newUser)
    setLoading(false)
  }, [])

  return (
    <UserContext.Provider value={{ user, updateUser, loading }}>
      {children}
    </UserContext.Provider>
  )
}

export function useUser() {
  const context = useContext(UserContext)
  if (!context) {
    throw new Error('useUser must be used within UserProvider')
  }
  return context
}

// App.tsx
function App() {
  return (
    <UserProvider>
      <Dashboard />
    </UserProvider>
  )
}

// Dashboard.tsx - No props needed
function Dashboard() {
  return <Sidebar />
}

// Sidebar.tsx - No props needed
function Sidebar() {
  return <UserMenu />
}

// UserMenu.tsx - No props needed
function UserMenu() {
  return <UserProfile />
}

// UserProfile.tsx - Uses hook directly
function UserProfile() {
  const { user, updateUser } = useUser()
  return <button onClick={() => updateUser(newUser)}>{user?.name}</button>
}
```

**Improvements:**
- ✅ Eliminated 4 levels of prop drilling
- ✅ Centralized user state management
- ✅ Cleaner component signatures
- ✅ Easy to add more user-related state

---

## Pattern 4: Extracting Custom Hooks

### Before: Repeated Logic

```tsx
// Component A
function ComponentA() {
  const [data, setData] = useState([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(null)

  useEffect(() => {
    setLoading(true)
    fetchData()
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [])

  return <div>{/* render */}</div>
}

// Component B - Same pattern repeated
function ComponentB() {
  const [data, setData] = useState([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(null)

  useEffect(() => {
    setLoading(true)
    fetchData()
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [])

  return <div>{/* render */}</div>
}
```

### After: Reusable Hook

```tsx
// hooks/useFetch.ts
export function useFetch<T>(fetchFn: () => Promise<T>) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)

  const execute = useCallback(async () => {
    setLoading(true)
    setError(null)

    try {
      const result = await fetchFn()
      setData(result)
    } catch (err) {
      setError(err instanceof Error ? err : new Error('Unknown error'))
    } finally {
      setLoading(false)
    }
  }, [fetchFn])

  useEffect(() => {
    execute()
  }, [execute])

  return { data, loading, error, refetch: execute }
}

// Component A - Clean and simple
function ComponentA() {
  const { data, loading, error } = useFetch(fetchData)

  if (loading) return <Spinner />
  if (error) return <Error error={error} />

  return <div>{/* render with data */}</div>
}

// Component B - Same clean pattern
function ComponentB() {
  const { data, loading, error, refetch } = useFetch(fetchData)

  if (loading) return <Spinner />
  if (error) return <Error error={error} onRetry={refetch} />

  return <div>{/* render with data */}</div>
}
```

**Improvements:**
- ✅ DRY (Don't Repeat Yourself)
- ✅ Centralized data fetching logic
- ✅ Easier to maintain and test
- ✅ Refetch capability included

---

## Pattern 5: Design System Extraction

### Before: Inline Styles Repeated

```tsx
// Multiple components with repeated button styles
function ComponentA() {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      Save
    </button>
  )
}

function ComponentB() {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
      Submit
    </button>
  )
}

function ComponentC() {
  return (
    <button className="px-2 py-1 bg-red-500 text-white rounded hover:bg-red-600 text-sm">
      Delete
    </button>
  )
}
```

### After: Button Component

```tsx
// components/ui/Button.tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  loading?: boolean
  disabled?: boolean
  onClick?: () => void
  children: ReactNode
}

const variants = {
  primary: 'bg-blue-500 hover:bg-blue-600 text-white',
  secondary: 'bg-gray-200 hover:bg-gray-300 text-gray-900',
  danger: 'bg-red-500 hover:bg-red-600 text-white'
}

const sizes = {
  sm: 'px-2 py-1 text-sm',
  md: 'px-4 py-2 text-base',
  lg: 'px-6 py-3 text-lg'
}

export default function Button({
  variant = 'primary',
  size = 'md',
  loading,
  disabled,
  onClick,
  children
}: ButtonProps) {
  return (
    <button
      className={`rounded ${variants[variant]} ${sizes[size]} ${disabled ? 'opacity-50 cursor-not-allowed' : ''}`}
      onClick={onClick}
      disabled={disabled || loading}
    >
      {loading ? <Spinner /> : children}
    </button>
  )
}

// Components now use Button
function ComponentA() {
  return <Button>Save</Button>
}

function ComponentB() {
  return <Button>Submit</Button>
}

function ComponentC() {
  return <Button variant="danger" size="sm">Delete</Button>
}
```

**Improvements:**
- ✅ Consistent design system
- ✅ Easy to update all buttons at once
- ✅ Built-in loading and disabled states
- ✅ TypeScript types for safety

---

## Pattern 6: Performance Optimization

### Before: Unnecessary Re-renders

```tsx
function ExpensiveList({ items, userId }) {
  // This component re-renders on every parent update
  const processedItems = items.map(item => ({
    ...item,
    processed: expensiveCalculation(item)
  }))

  return (
    <div>
      {processedItems.map(item => (
        <ExpensiveListItem key={item.id} item={item} />
      ))}
    </div>
  )
}
```

### After: Memoization

```tsx
const ExpensiveList = memo(function ExpensiveList({ items, userId }) {
  // useMemo prevents recalculation on every render
  const processedItems = useMemo(() => {
    return items.map(item => ({
      ...item,
      processed: expensiveCalculation(item)
    }))
  }, [items]) // Only recalculate when items change

  return (
    <div>
      {processedItems.map(item => (
        <ExpensiveListItem key={item.id} item={item} />
      ))}
    </div>
  )
})

// Item component also memoized
const ExpensiveListItem = memo(function ExpensiveListItem({ item }) {
  return <div>{item.name}: {item.processed}</div>
})
```

**Improvements:**
- ✅ Prevents unnecessary re-renders
- ✅ Expensive calculations cached
- ✅ Better performance with large lists

---

## Safety Rules

The Component Refactorer follows these safety rules:

### Auto-Applied (Safe Changes)
- Adding try-catch blocks
- Adding loading states
- Adding TypeScript types
- Formatting code
- Organizing imports

### Requires Confirmation (Risky Changes)
- Splitting components
- Extracting hooks
- Changing state management
- Modifying data flow
- Deleting code

### Always Creates Backup
Before any refactoring, creates:
- `.backups/[timestamp]/` directory
- Manifest of changes
- Git stash (if repository detected)
