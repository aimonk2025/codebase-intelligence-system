---
name: code-quality-enforcer
description: Automated code quality enforcement tool that runs linting, formatting, type checking, and custom quality rules on your codebase. Detects issues, auto-fixes safe problems, organizes imports, and provides detailed quality reports with scores. Use when user asks to "lint my code", "format code", "check code quality", "run prettier", "fix eslint errors", or "enforce quality standards".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: quality
  tags: [code-quality, linting, formatting, typescript, eslint, prettier]
  requires: pr-description-generator
---

# Code Quality Enforcer

## Overview
An automated code quality enforcement tool that runs linting, formatting, type checking, and custom quality rules on your codebase. Detects issues, auto-fixes safe problems, and provides detailed reports with fix suggestions. Ensures code meets quality standards before PR creation.

## What This Skill Does

This skill enforces code quality by:

1. **Auto-Detecting Tools**: Finds ESLint, Prettier, TypeScript, Stylelint configs
2. **Running Linters**: ESLint, Stylelint, custom linters
3. **Formatting Code**: Prettier, auto-formatting
4. **Type Checking**: TypeScript, Flow type validation
5. **Auto-Fixing**: Safe fixes applied automatically
6. **Custom Rules**: Enforces project-specific quality standards
7. **Import Organization**: Sorts and cleans imports
8. **Reporting**: Detailed reports with fix suggestions
9. **Git Integration**: Stages fixed files, prepares for commit

**Safety:**
- Only auto-fixes safe changes (formatting, unused imports)
- Asks before risky fixes (type errors, logic changes)
- Creates backup before bulk fixes
- Provides diff preview for review

## Prerequisites

**Required:**
- Codebase with files to check

**Optional:**
- ESLint config (.eslintrc.*)
- Prettier config (.prettierrc)
- TypeScript config (tsconfig.json)
- Stylelint config (.stylelintrc)

**Auto-installs:**
- Missing tools (with confirmation)
- Default configs if none exist

## How to Use This Skill

### Trigger

**Automatic (after Skill 4):**
```
[Skill 4 completes PR description]
↓
Skill 5: "Run code quality checks before PR? (yes/no)"
```

**Manual:**
```
"Use code quality enforcer skill"
"Lint and format my code"
"Check code quality"
"Fix code style issues"
"Run prettier and eslint"
```

## Quality Checks Performed

### 1. ESLint (JavaScript/TypeScript)
Checks for:
- Code style violations
- Potential bugs
- Best practice violations
- React/JSX issues
- Accessibility issues (eslint-plugin-jsx-a11y)
- Import/export issues

Auto-fixes:
- Semicolons, quotes, spacing
- Unused variables (safe removals)
- Import sorting
- Simple style issues

### 2. Prettier (Formatting)
Formats:
- JavaScript/TypeScript files
- JSON, YAML, Markdown
- CSS/SCSS files
- HTML files

Settings:
- Uses project config or defaults
- Consistent formatting across team
- No manual formatting needed

### 3. TypeScript Compiler
Checks:
- Type errors
- Type mismatches
- Missing types
- Strict mode violations

Suggests:
- Type annotations
- Interface definitions
- Type fixes

### 4. Stylelint (CSS/SCSS)
Checks:
- CSS syntax errors
- Property order
- Naming conventions
- Best practices

Auto-fixes:
- Property order
- Color format
- Unit consistency

### 5. Import Organization
Organizes imports:
- Removes unused imports
- Sorts imports alphabetically
- Groups imports (external, internal, relative)
- Formats import statements

Example:
```typescript
// Before
import { useState } from 'react'
import { Button } from './Button'
import axios from 'axios'
import { useEffect, useMemo } from 'react'
import './styles.css'

// After
import { useEffect, useMemo, useState } from 'react'
import axios from 'axios'

import { Button } from './Button'

import './styles.css'
```

### 6. Custom Quality Rules

**File Size Check**
- Warns if file > 500 lines
- Suggests splitting large files

**Complexity Check**
- Uses ESLint complexity rules
- Flags functions with cyclomatic complexity > 20

**Comment Requirements**
- Enforces JSDoc for exported functions
- Warns on TODO comments in production

**Naming Conventions**
- Component files: PascalCase
- Utility files: camelCase
- Constants: UPPER_SNAKE_CASE

## Interactive Workflow

### Step 1: Tool Detection
Detects installed tools and configurations

### Step 2: Scope Selection
User selects what to check:
1. Changed files only (git diff) - Fast
2. All source files (src/**/*) - Comprehensive
3. Specific files/directories
4. Staged files only (git staged)

### Step 3: Quality Checks
Runs selected tools with progress updates

### Step 4: Review Results
Shows:
- Errors found
- Warnings
- Auto-fixed issues
- Manual fixes needed

### Step 5: Apply Fixes
User can:
- Auto-apply all safe fixes
- Review each fix individually
- Skip certain fixes
- Manually edit

### Step 6: Validation
Re-runs checks to ensure all issues resolved

## Quality Score Calculation

Calculates score (0-100) based on:

```
score = 100

# Deductions
score -= (eslint_errors * 2)
score -= (eslint_warnings * 0.5)
score -= (type_errors * 3)
score -= (formatting_issues * 0.1)
score -= (unused_imports * 0.5)
score -= (complexity_violations * 2)

# Caps
score = max(0, score)
score = min(100, score)

# Rating
90-100: Excellent
80-89: Good
70-79: Fair
60-69: Poor
<60: Needs Work
```

## Quality Report

Generates detailed report:

```markdown
# Code Quality Report
*Generated: 2026-01-19 14:30*

## Overall Score: 95/100 (Excellent)

## Summary
- Files checked: 15
- Errors: 0
- Warnings: 3
- Auto-fixed: 12 issues
- Manual fixes needed: 3

## ESLint Results
✓ No errors
⚠ 3 warnings:
  - src/utils/helpers.ts:23 - Prefer const over let
  - src/components/Button.tsx:45 - Unused variable 'temp'
  - src/hooks/useForm.ts:67 - Consider using optional chaining

## Prettier Results
✓ All files formatted correctly
✓ 8 files auto-formatted

## TypeScript Results
✓ No type errors
✓ Strict mode enabled
✓ All exports have types

## Import Organization
✓ All imports organized
✓ 5 unused imports removed
✓ Imports sorted alphabetically

## Custom Rules
✓ No files exceed 500 lines
✓ No functions exceed complexity 20
✓ All exported functions have JSDoc
⚠ 2 TODO comments found (consider addressing)

## Files Fixed
- src/components/UserProfile.tsx (formatted, imports organized)
- src/components/Button.tsx (formatted, unused import removed)
- src/hooks/useForm.ts (formatted)
- src/utils/helpers.ts (imports organized)
... (8 more files)

## Recommendations
1. Address 3 ESLint warnings
2. Remove TODO comments or create issues
3. Consider adding unit tests for new components

## Next Steps
✓ Code is ready for commit
✓ Quality standards met
✓ Safe to create PR
```

## Configuration

Users can customize via `.code-quality-enforcer-config.json`:

```json
{
  "tools": {
    "eslint": {
      "enabled": true,
      "autoFix": true,
      "rules": {}
    },
    "prettier": {
      "enabled": true,
      "autoFormat": true,
      "config": ".prettierrc"
    },
    "typescript": {
      "enabled": true,
      "strict": true,
      "checkOnlyChanged": false
    },
    "stylelint": {
      "enabled": true,
      "autoFix": true
    }
  },
  "scope": {
    "defaultScope": "changed",
    "include": ["src/**/*"],
    "exclude": ["**/*.test.*", "**/*.spec.*", "dist/**"]
  },
  "qualityScore": {
    "errorWeight": 2,
    "warningWeight": 0.5,
    "typeErrorWeight": 3,
    "passingThreshold": 80
  },
  "customRules": {
    "maxFileSize": 500,
    "maxComplexity": 20,
    "requireJSDoc": true,
    "warnOnTodo": true
  },
  "imports": {
    "organizeImports": true,
    "removeUnused": true,
    "sortImports": true,
    "groupImports": true
  },
  "git": {
    "stageFixedFiles": true,
    "createCommit": false
  },
  "output": {
    "generateReport": true,
    "reportFile": "quality-report.md",
    "verbose": true,
    "showDiff": true
  }
}
```

## Integration with Other Skills

### Skill 4 → Skill 5
PR description created → Code Quality Enforcer validates before marking PR ready

### Skill 5 → Skill 6
Quality checks pass → Test Validator runs tests

### Skill 2 → Skill 5
Refactoring complete → Quality Enforcer ensures code standards

## Common Issues and Fixes

### Issue: ESLint errors after refactoring
**Solution**: Run auto-fix, review remaining errors

### Issue: TypeScript errors in new files
**Solution**: Add missing type definitions, use suggested fixes

### Issue: Prettier conflicts with ESLint
**Solution**: Use eslint-config-prettier to disable conflicting rules

### Issue: Too many warnings
**Solution**: Adjust ESLint rules in config, or fix gradually

### Issue: Import organization breaks code
**Solution**: Verify side-effect imports are preserved

## Best Practices

1. **Run before every commit** - Catch issues early
2. **Auto-fix safe issues** - Don't waste time on formatting
3. **Review manual fixes** - Understand what's being changed
4. **Keep configs updated** - Stay current with best practices
5. **Use strict mode** - TypeScript strict mode catches more issues
6. **Stage fixed files** - Prepare for commit automatically
7. **Set quality thresholds** - Enforce minimum standards
8. **Integrate with CI** - Ensure quality in pipeline
9. **Review quality reports** - Track improvements over time
10. **Share configs** - Keep team standards consistent

## Limitations

- Cannot fix complex logic errors
- May need manual intervention for ambiguous cases
- Config conflicts may need resolution
- Some rules may be project-specific
- Auto-fixes are conservative (safer but less comprehensive)
- Performance impact on very large codebases
