# ESLint Configuration Examples

This document shows recommended ESLint configurations for use with the Code Quality Enforcer skill.

---

## Recommended ESLint Config (React + TypeScript)

### .eslintrc.json

```json
{
  "root": true,
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2022,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    },
    "project": "./tsconfig.json"
  },
  "env": {
    "browser": true,
    "es2022": true,
    "node": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "plugin:import/recommended",
    "plugin:import/typescript",
    "prettier"
  ],
  "plugins": [
    "@typescript-eslint",
    "react",
    "react-hooks",
    "jsx-a11y",
    "import"
  ],
  "settings": {
    "react": {
      "version": "detect"
    },
    "import/resolver": {
      "typescript": {
        "alwaysTryTypes": true
      },
      "node": {
        "extensions": [".js", ".jsx", ".ts", ".tsx"]
      }
    }
  },
  "rules": {
    // TypeScript
    "@typescript-eslint/no-unused-vars": [
      "error",
      {
        "argsIgnorePattern": "^_",
        "varsIgnorePattern": "^_"
      }
    ],
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "@typescript-eslint/no-non-null-assertion": "warn",

    // React
    "react/react-in-jsx-scope": "off",
    "react/prop-types": "off",
    "react/jsx-uses-react": "off",
    "react/jsx-no-target-blank": "error",
    "react/jsx-key": ["error", { "checkFragmentShorthand": true }],

    // React Hooks
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",

    // Import
    "import/order": [
      "error",
      {
        "groups": [
          "builtin",
          "external",
          "internal",
          "parent",
          "sibling",
          "index"
        ],
        "pathGroups": [
          {
            "pattern": "react",
            "group": "external",
            "position": "before"
          },
          {
            "pattern": "@/**",
            "group": "internal"
          }
        ],
        "pathGroupsExcludedImportTypes": ["react"],
        "newlines-between": "always",
        "alphabetize": {
          "order": "asc",
          "caseInsensitive": true
        }
      }
    ],
    "import/no-unresolved": "error",
    "import/no-duplicates": "error",

    // Accessibility
    "jsx-a11y/anchor-is-valid": "warn",
    "jsx-a11y/click-events-have-key-events": "warn",
    "jsx-a11y/no-static-element-interactions": "warn",

    // General
    "no-console": ["warn", { "allow": ["warn", "error"] }],
    "no-debugger": "error",
    "prefer-const": "error",
    "no-var": "error"
  },
  "overrides": [
    {
      "files": ["**/*.test.ts", "**/*.test.tsx", "**/*.spec.ts", "**/*.spec.tsx"],
      "env": {
        "jest": true
      },
      "rules": {
        "@typescript-eslint/no-explicit-any": "off"
      }
    }
  ]
}
```

---

## Prettier Configuration

### .prettierrc

```json
{
  "semi": false,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "bracketSpacing": true,
  "jsxSingleQuote": false,
  "jsxBracketSameLine": false
}
```

### .prettierignore

```
node_modules
.next
out
build
dist
coverage
.cache
*.min.js
*.min.css
package-lock.json
yarn.lock
```

---

## ESLint + Prettier Integration

### package.json scripts

```json
{
  "scripts": {
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix",
    "format": "prettier --write \"**/*.{js,jsx,ts,tsx,json,md,css}\"",
    "format:check": "prettier --check \"**/*.{js,jsx,ts,.tsx,json,md,css}\"",
    "type-check": "tsc --noEmit",
    "quality": "npm run lint && npm run format:check && npm run type-check"
  },
  "devDependencies": {
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "eslint": "^8.50.0",
    "eslint-config-prettier": "^9.0.0",
    "eslint-plugin-import": "^2.28.0",
    "eslint-plugin-jsx-a11y": "^6.7.1",
    "eslint-plugin-react": "^7.33.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "prettier": "^3.0.0",
    "typescript": "^5.2.0"
  }
}
```

---

## Next.js Specific Config

### next.config.js

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  swcMinify: true,
  eslint: {
    dirs: ['app', 'pages', 'components', 'lib', 'utils']
  },
  // Additional Next.js config
}

module.exports = nextConfig
```

### .eslintrc.json (Next.js additions)

```json
{
  "extends": [
    "next/core-web-vitals",
    // ... other extends
  ],
  "rules": {
    "@next/next/no-html-link-for-pages": "error",
    "@next/next/no-img-element": "warn"
  }
}
```

---

## Common ESLint Errors and Fixes

### Error: Missing dependency in useEffect

**Error:**
```
React Hook useEffect has a missing dependency: 'userId'. Either include it or remove the dependency array.
```

**Fix:**
```tsx
// Before
useEffect(() => {
  fetchUser(userId)
}, []) // Missing userId

// After
useEffect(() => {
  fetchUser(userId)
}, [userId]) // Added userId
```

---

### Error: Unused variable

**Error:**
```
'React' is defined but never used.
```

**Fix:**
```tsx
// Before
import React from 'react' // Not needed in React 17+

// After
// Remove the import, or use it
```

---

### Error: Any type used

**Error:**
```
Unexpected any. Specify a different type.
```

**Fix:**
```tsx
// Before
function handleClick(event: any) {
  // ...
}

// After
function handleClick(event: React.MouseEvent<HTMLButtonElement>) {
  // ...
}
```

---

### Error: Missing key prop

**Error:**
```
Missing "key" prop for element in iterator
```

**Fix:**
```tsx
// Before
{items.map(item => <div>{item.name}</div>)}

// After
{items.map(item => <div key={item.id}>{item.name}</div>)}
```

---

## VSCode Integration

### .vscode/settings.json

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

### .vscode/extensions.json

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss"
  ]
}
```

---

## Git Hooks with Husky

### .husky/pre-commit

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Run lint-staged
npx lint-staged
```

### package.json (lint-staged)

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css}": [
      "prettier --write"
    ]
  },
  "devDependencies": {
    "husky": "^8.0.0",
    "lint-staged": "^14.0.0"
  }
}
```

---

## CI/CD Integration

### .github/workflows/quality.yml

```yaml
name: Code Quality

on:
  pull_request:
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Check formatting
        run: npm run format:check

      - name: Type check
        run: npm run type-check

      - name: Run tests
        run: npm test -- --coverage
```

---

## Custom ESLint Rules

### Creating Custom Rules

```javascript
// .eslintrc.js
module.exports = {
  rules: {
    // Enforce max component complexity
    'complexity': ['error', 20],

    // Enforce max lines per file
    'max-lines': ['warn', {
      'max': 500,
      'skipBlankLines': true,
      'skipComments': true
    }],

    // Enforce max function length
    'max-lines-per-function': ['warn', {
      'max': 100,
      'skipBlankLines': true,
      'skipComments': true
    }],

    // Enforce JSDoc for exported functions
    'require-jsdoc': ['warn', {
      'require': {
        'FunctionDeclaration': true,
        'MethodDefinition': false,
        'ClassDeclaration': false,
        'ArrowFunctionExpression': false
      }
    }]
  }
}
```

---

## Troubleshooting

### Issue: ESLint not finding TypeScript files

**Solution:** Add to .eslintrc.json:
```json
{
  "settings": {
    "import/resolver": {
      "typescript": {}
    }
  }
}
```

### Issue: Prettier and ESLint conflicts

**Solution:** Install and use eslint-config-prettier:
```bash
npm install --save-dev eslint-config-prettier
```

Add to .eslintrc.json:
```json
{
  "extends": [
    // ... other extends
    "prettier" // Must be last
  ]
}
```
