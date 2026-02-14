# Test Examples

This document provides examples of tests for React components, hooks, and utilities.

---

## Example 1: Simple Component Test (Jest + React Testing Library)

### Component: Button.tsx

```tsx
// components/ui/Button.tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger'
  loading?: boolean
  disabled?: boolean
  onClick?: () => void
  children: React.ReactNode
}

export default function Button({
  variant = 'primary',
  loading = false,
  disabled = false,
  onClick,
  children
}: ButtonProps) {
  return (
    <button
      className={`button button--${variant}`}
      disabled={disabled || loading}
      onClick={onClick}
    >
      {loading ? <Spinner /> : children}
    </button>
  )
}
```

### Test: Button.test.tsx

```tsx
// components/ui/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import Button from './Button'

describe('Button', () => {
  it('renders with default props', () => {
    render(<Button>Click me</Button>)
    const button = screen.getByRole('button', { name: /click me/i })
    expect(button).toBeInTheDocument()
    expect(button).toHaveClass('button--primary')
  })

  it('applies variant className', () => {
    render(<Button variant="danger">Delete</Button>)
    const button = screen.getByRole('button')
    expect(button).toHaveClass('button--danger')
  })

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click me</Button>)

    const button = screen.getByRole('button')
    fireEvent.click(button)

    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>)
    const button = screen.getByRole('button')
    expect(button).toBeDisabled()
  })

  it('shows spinner when loading', () => {
    render(<Button loading>Save</Button>)
    expect(screen.getByTestId('spinner')).toBeInTheDocument()
    expect(screen.queryByText('Save')).not.toBeInTheDocument()
  })

  it('is disabled when loading', () => {
    render(<Button loading>Save</Button>)
    const button = screen.getByRole('button')
    expect(button).toBeDisabled()
  })

  it('does not call onClick when disabled', () => {
    const handleClick = jest.fn()
    render(<Button disabled onClick={handleClick}>Click me</Button>)

    const button = screen.getByRole('button')
    fireEvent.click(button)

    expect(handleClick).not.toHaveBeenCalled()
  })
})
```

---

## Example 2: Component with Async Operations

### Component: UserProfile.tsx

```tsx
// components/UserProfile.tsx
import { useState, useEffect } from 'react'
import { fetchUser } from '@/api'
import type { User } from '@/types'

interface UserProfileProps {
  userId: string
}

export default function UserProfile({ userId }: UserProfileProps) {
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
    </div>
  )
}
```

### Test: UserProfile.test.tsx

```tsx
// components/UserProfile.test.tsx
import { render, screen, waitFor } from '@testing-library/react'
import UserProfile from './UserProfile'
import { fetchUser } from '@/api'

jest.mock('@/api')

const mockFetchUser = fetchUser as jest.MockedFunction<typeof fetchUser>

describe('UserProfile', () => {
  const mockUser = {
    id: '1',
    name: 'John Doe',
    email: 'john@example.com'
  }

  beforeEach(() => {
    jest.clearAllMocks()
  })

  it('shows loading state initially', () => {
    mockFetchUser.mockImplementation(() => new Promise(() => {})) // Never resolves

    render(<UserProfile userId="1" />)
    expect(screen.getByText('Loading...')).toBeInTheDocument()
  })

  it('displays user data after successful fetch', async () => {
    mockFetchUser.mockResolvedValue(mockUser)

    render(<UserProfile userId="1" />)

    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument()
    })

    expect(screen.getByText('john@example.com')).toBeInTheDocument()
  })

  it('shows error message on fetch failure', async () => {
    mockFetchUser.mockRejectedValue(new Error('Network error'))

    render(<UserProfile userId="1" />)

    await waitFor(() => {
      expect(screen.getByText('Error: Failed to load user')).toBeInTheDocument()
    })
  })

  it('refetches user when userId changes', async () => {
    mockFetchUser.mockResolvedValue(mockUser)

    const { rerender } = render(<UserProfile userId="1" />)

    await waitFor(() => {
      expect(mockFetchUser).toHaveBeenCalledWith('1')
    })

    const newUser = { ...mockUser, id: '2', name: 'Jane Doe' }
    mockFetchUser.mockResolvedValue(newUser)

    rerender(<UserProfile userId="2" />)

    await waitFor(() => {
      expect(mockFetchUser).toHaveBeenCalledWith('2')
      expect(screen.getByText('Jane Doe')).toBeInTheDocument()
    })
  })
})
```

---

## Example 3: Custom Hook Test

### Hook: useForm.ts

```tsx
// hooks/useForm.ts
import { useState, useCallback } from 'react'

export function useForm<T>(initialValues: T) {
  const [values, setValues] = useState<T>(initialValues)
  const [errors, setErrors] = useState<Partial<Record<keyof T, string>>>({})
  const [touched, setTouched] = useState<Partial<Record<keyof T, boolean>>>({})

  const handleChange = useCallback((field: keyof T, value: any) => {
    setValues(prev => ({ ...prev, [field]: value }))
    setErrors(prev => ({ ...prev, [field]: undefined }))
  }, [])

  const handleBlur = useCallback((field: keyof T) => {
    setTouched(prev => ({ ...prev, [field]: true }))
  }, [])

  const setError = useCallback((field: keyof T, message: string) => {
    setErrors(prev => ({ ...prev, [field]: message }))
  }, [])

  const reset = useCallback(() => {
    setValues(initialValues)
    setErrors({})
    setTouched({})
  }, [initialValues])

  return {
    values,
    errors,
    touched,
    handleChange,
    handleBlur,
    setError,
    reset
  }
}
```

### Test: useForm.test.ts

```tsx
// hooks/useForm.test.ts
import { renderHook, act } from '@testing-library/react'
import { useForm } from './useForm'

describe('useForm', () => {
  const initialValues = {
    name: '',
    email: ''
  }

  it('initializes with provided values', () => {
    const { result } = renderHook(() => useForm(initialValues))

    expect(result.current.values).toEqual(initialValues)
    expect(result.current.errors).toEqual({})
    expect(result.current.touched).toEqual({})
  })

  it('updates field value on handleChange', () => {
    const { result } = renderHook(() => useForm(initialValues))

    act(() => {
      result.current.handleChange('name', 'John Doe')
    })

    expect(result.current.values.name).toBe('John Doe')
  })

  it('clears error when field changes', () => {
    const { result } = renderHook(() => useForm(initialValues))

    act(() => {
      result.current.setError('name', 'Required')
    })

    expect(result.current.errors.name).toBe('Required')

    act(() => {
      result.current.handleChange('name', 'John')
    })

    expect(result.current.errors.name).toBeUndefined()
  })

  it('marks field as touched on handleBlur', () => {
    const { result } = renderHook(() => useForm(initialValues))

    act(() => {
      result.current.handleBlur('email')
    })

    expect(result.current.touched.email).toBe(true)
  })

  it('sets field error', () => {
    const { result } = renderHook(() => useForm(initialValues))

    act(() => {
      result.current.setError('email', 'Invalid email')
    })

    expect(result.current.errors.email).toBe('Invalid email')
  })

  it('resets form to initial values', () => {
    const { result } = renderHook(() => useForm(initialValues))

    act(() => {
      result.current.handleChange('name', 'John')
      result.current.setError('email', 'Invalid')
      result.current.handleBlur('name')
    })

    act(() => {
      result.current.reset()
    })

    expect(result.current.values).toEqual(initialValues)
    expect(result.current.errors).toEqual({})
    expect(result.current.touched).toEqual({})
  })
})
```

---

## Example 4: Integration Test

### Integration: UserFlow.test.tsx

```tsx
// tests/integration/UserFlow.test.tsx
import { render, screen, waitFor, within } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { UserProfile } from '@/components'
import { server } from '@/mocks/server'
import { rest } from 'msw'

describe('User Profile Flow', () => {
  it('user can view and edit their profile', async () => {
    const user = userEvent.setup()

    render(<UserProfile userId="1" />)

    // Wait for profile to load
    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument()
    })

    // Click edit button
    const editButton = screen.getByRole('button', { name: /edit/i })
    await user.click(editButton)

    // Form should appear
    const nameInput = screen.getByLabelText(/name/i)
    expect(nameInput).toHaveValue('John Doe')

    // Edit name
    await user.clear(nameInput)
    await user.type(nameInput, 'Jane Doe')

    // Submit form
    const saveButton = screen.getByRole('button', { name: /save/i })
    await user.click(saveButton)

    // Should show updated name
    await waitFor(() => {
      expect(screen.getByText('Jane Doe')).toBeInTheDocument()
    })
  })

  it('shows error when save fails', async () => {
    const user = userEvent.setup()

    // Mock API error
    server.use(
      rest.put('/api/users/:id', (req, res, ctx) => {
        return res(ctx.status(500), ctx.json({ error: 'Server error' }))
      })
    )

    render(<UserProfile userId="1" />)

    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument()
    })

    const editButton = screen.getByRole('button', { name: /edit/i })
    await user.click(editButton)

    const nameInput = screen.getByLabelText(/name/i)
    await user.clear(nameInput)
    await user.type(nameInput, 'Jane Doe')

    const saveButton = screen.getByRole('button', { name: /save/i })
    await user.click(saveButton)

    // Should show error message
    await waitFor(() => {
      expect(screen.getByText(/failed to save/i)).toBeInTheDocument()
    })
  })
})
```

---

## Example 5: Snapshot Test

### Snapshot: Button.snapshot.test.tsx

```tsx
// components/ui/Button.snapshot.test.tsx
import { render } from '@testing-library/react'
import Button from './Button'

describe('Button snapshots', () => {
  it('renders primary button correctly', () => {
    const { container } = render(<Button>Click me</Button>)
    expect(container.firstChild).toMatchSnapshot()
  })

  it('renders secondary button correctly', () => {
    const { container } = render(<Button variant="secondary">Click me</Button>)
    expect(container.firstChild).toMatchSnapshot()
  })

  it('renders danger button correctly', () => {
    const { container } = render(<Button variant="danger">Delete</Button>)
    expect(container.firstChild).toMatchSnapshot()
  })

  it('renders loading button correctly', () => {
    const { container } = render(<Button loading>Save</Button>)
    expect(container.firstChild).toMatchSnapshot()
  })

  it('renders disabled button correctly', () => {
    const { container } = render(<Button disabled>Click me</Button>)
    expect(container.firstChild).toMatchSnapshot()
  })
})
```

---

## Test Coverage Best Practices

### Aim for These Coverage Targets

```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "statements": 80,
        "branches": 75,
        "functions": 80,
        "lines": 80
      },
      "./src/components/": {
        "statements": 90,
        "branches": 85,
        "functions": 90,
        "lines": 90
      }
    }
  }
}
```

### What to Test

**✅ DO test:**
- Component rendering
- User interactions (clicks, typing, etc.)
- State changes
- API calls and responses
- Error handling
- Edge cases
- Accessibility

**❌ DON'T test:**
- Implementation details
- Third-party library internals
- CSS styles (use visual regression instead)

---

## Common Testing Patterns

### Pattern: Testing Async State Changes

```tsx
it('shows loading then data', async () => {
  render(<Component />)

  // Initial loading state
  expect(screen.getByText('Loading...')).toBeInTheDocument()

  // Wait for data to load
  await waitFor(() => {
    expect(screen.getByText('Data loaded')).toBeInTheDocument()
  })

  // Loading should be gone
  expect(screen.queryByText('Loading...')).not.toBeInTheDocument()
})
```

### Pattern: Testing Form Submissions

```tsx
it('submits form with correct data', async () => {
  const user = userEvent.setup()
  const onSubmit = jest.fn()

  render(<Form onSubmit={onSubmit} />)

  await user.type(screen.getByLabelText(/name/i), 'John Doe')
  await user.type(screen.getByLabelText(/email/i), 'john@example.com')
  await user.click(screen.getByRole('button', { name: /submit/i }))

  expect(onSubmit).toHaveBeenCalledWith({
    name: 'John Doe',
    email: 'john@example.com'
  })
})
```

### Pattern: Testing Error States

```tsx
it('shows error message on failure', async () => {
  mockApi.mockRejectedValue(new Error('Failed'))

  render(<Component />)

  await waitFor(() => {
    expect(screen.getByRole('alert')).toHaveTextContent('Failed')
  })
})
```
