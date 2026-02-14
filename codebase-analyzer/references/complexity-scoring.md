# Complexity Scoring Algorithm

This document explains how the Codebase Analyzer calculates complexity scores for components.

## Formula

```javascript
complexity_score = 0

// State complexity
complexity_score += len(useState_hooks) * 1
complexity_score += len(useReducer_hooks) * 2
complexity_score += len(context_consumed) * 1.5

// Side effects complexity
complexity_score += len(useEffect_hooks) * 2
complexity_score += async_operations_count * 1.5

// Props complexity
complexity_score += len(required_props) * 0.5
complexity_score += props_drilling_depth * 3

// Conditional rendering
complexity_score += conditional_returns_count * 1

// File size penalty
complexity_score += (lines_of_code / 100) * 0.5
```

## Rating Scale

- **0-10**: Simple (Easy to maintain)
- **10-20**: Moderate (Normal complexity)
- **20-30**: Complex (Consider refactoring)
- **30+**: Very Complex (Refactoring recommended)

## Examples

### Simple Component (Score: 8)

```tsx
// UserAvatar.tsx
import { User } from '@/types'

interface UserAvatarProps {
  user: User
  size?: 'sm' | 'md' | 'lg'
}

export default function UserAvatar({ user, size = 'md' }: UserAvatarProps) {
  return (
    <img
      src={user.avatar}
      alt={user.name}
      className={`avatar-${size}`}
    />
  )
}
```

**Complexity Breakdown:**
- useState: 0 × 1 = 0
- useEffect: 0 × 2 = 0
- Required props: 2 × 0.5 = 1
- Conditional returns: 0 × 1 = 0
- File size: 15 lines / 100 × 0.5 = 0.075
- **Total: 1.075** → Simple

---

### Moderate Component (Score: 18)

```tsx
// UserProfile.tsx
import { useState, useEffect } from 'react'
import { User } from '@/types'
import { fetchUser } from '@/api'

interface UserProfileProps {
  userId: string
  onEdit?: () => void
}

export default function UserProfile({ userId, onEdit }: UserProfileProps) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    async function loadUser() {
      setLoading(true)
      try {
        const data = await fetchUser(userId)
        setUser(data)
      } catch (err) {
        setError('Failed to load user')
      } finally {
        setLoading(false)
      }
    }
    loadUser()
  }, [userId])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>
  if (!user) return null

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      {onEdit && <button onClick={onEdit}>Edit</button>}
    </div>
  )
}
```

**Complexity Breakdown:**
- useState: 3 × 1 = 3
- useEffect: 1 × 2 = 2
- Async operations: 1 × 1.5 = 1.5
- Required props: 2 × 0.5 = 1
- Conditional returns: 3 × 1 = 3
- File size: 45 lines / 100 × 0.5 = 0.225
- **Total: 10.725** → Moderate

---

### Complex Component (Score: 35)

```tsx
// Dashboard.tsx
import { useState, useEffect, useContext, useCallback, useMemo } from 'react'
import { UserContext } from '@/context/UserContext'
import { ThemeContext } from '@/context/ThemeContext'
import { AnalyticsContext } from '@/context/AnalyticsContext'
import { fetchDashboardData, updateWidget, deleteWidget } from '@/api'

interface DashboardProps {
  userId: string
  workspaceId: string
  permissions: string[]
  onWidgetAdd?: () => void
  onWidgetRemove?: (id: string) => void
  filters?: Record<string, any>
}

export default function Dashboard({
  userId,
  workspaceId,
  permissions,
  onWidgetAdd,
  onWidgetRemove,
  filters
}: DashboardProps) {
  const user = useContext(UserContext)
  const theme = useContext(ThemeContext)
  const analytics = useContext(AnalyticsContext)

  const [widgets, setWidgets] = useState([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(null)
  const [selectedWidget, setSelectedWidget] = useState(null)
  const [editMode, setEditMode] = useState(false)

  useEffect(() => {
    loadDashboard()
  }, [userId, workspaceId])

  useEffect(() => {
    if (filters) {
      applyFilters(filters)
    }
  }, [filters])

  useEffect(() => {
    analytics.track('dashboard_view', { userId, workspaceId })
  }, [])

  const loadDashboard = async () => {
    setLoading(true)
    try {
      const data = await fetchDashboardData(userId, workspaceId)
      setWidgets(data.widgets)
    } catch (err) {
      setError('Failed to load dashboard')
    } finally {
      setLoading(false)
    }
  }

  const handleWidgetUpdate = useCallback(async (widgetId, updates) => {
    try {
      await updateWidget(widgetId, updates)
      setWidgets(prev => prev.map(w => w.id === widgetId ? { ...w, ...updates } : w))
    } catch (err) {
      setError('Failed to update widget')
    }
  }, [])

  const handleWidgetDelete = useCallback(async (widgetId) => {
    try {
      await deleteWidget(widgetId)
      setWidgets(prev => prev.filter(w => w.id !== widgetId))
      onWidgetRemove?.(widgetId)
    } catch (err) {
      setError('Failed to delete widget')
    }
  }, [onWidgetRemove])

  const filteredWidgets = useMemo(() => {
    return widgets.filter(w => permissions.includes(w.requiredPermission))
  }, [widgets, permissions])

  if (loading) return <LoadingSpinner />
  if (error) return <ErrorMessage error={error} />
  if (!user) return <Redirect to="/login" />

  return (
    <div className={theme.dashboard}>
      {/* Complex rendering logic */}
    </div>
  )
}
```

**Complexity Breakdown:**
- useState: 5 × 1 = 5
- useContext: 3 × 1.5 = 4.5
- useEffect: 3 × 2 = 6
- useCallback: 2 × 1 = 2
- useMemo: 1 × 1 = 1
- Async operations: 3 × 1.5 = 4.5
- Required props: 6 × 0.5 = 3
- Conditional returns: 3 × 1 = 3
- File size: 95 lines / 100 × 0.5 = 0.475
- **Total: 29.475** → Complex (approaching Very Complex)

## Recommendations by Score

### Score 0-10 (Simple)
- ✅ No action needed
- Component is well-designed and maintainable

### Score 10-20 (Moderate)
- Consider splitting if adding more features
- Monitor growth to prevent complexity increase

### Score 20-30 (Complex)
- **Recommended:** Split into smaller components
- Extract custom hooks for logic
- Reduce prop drilling with Context

### Score 30+ (Very Complex)
- **Action Required:** Refactoring needed
- High maintenance cost
- Difficult to test and debug
- Risk of bugs increases significantly

## Impact on Audit Report

Components are categorized in the audit report:

```markdown
## Component Complexity Distribution

Simple (0-10): 23 components (49%)
Moderate (10-20): 18 components (38%)
Complex (20-30): 5 components (11%)
Very Complex (30+): 1 component (2%)

### Components Requiring Refactoring (Score > 20):
1. Dashboard.tsx - Score: 35 (Very Complex) - HIGH PRIORITY
2. UserProfile.tsx - Score: 28 (Complex)
3. CheckoutFlow.tsx - Score: 26 (Complex)
4. SettingsPanel.tsx - Score: 24 (Complex)
5. DataTable.tsx - Score: 22 (Complex)
```

## Customization

Users can adjust weights in `.codebase-analyzer-config.json`:

```json
{
  "complexity": {
    "weights": {
      "useState": 1,
      "useReducer": 2,
      "useContext": 1.5,
      "useEffect": 2,
      "asyncOperations": 1.5,
      "requiredProps": 0.5,
      "propDrillingDepth": 3,
      "conditionalReturns": 1,
      "fileSizePerLine": 0.005
    },
    "thresholds": {
      "simple": 10,
      "moderate": 20,
      "complex": 30
    }
  }
}
```
