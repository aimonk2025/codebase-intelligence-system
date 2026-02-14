---
name: component-refactorer
description: Intelligent code refactoring tool that reads CODEBASE_AUDIT.md and applies automated fixes, splits complex components, extracts design patterns, and performs safe code transformations. Uses hybrid approach - auto-applies safe changes, asks for confirmation on risky ones. Use when user asks to "refactor my components", "apply audit improvements", "fix the issues found", or "split complex components".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: refactoring
  tags: [refactoring, component-splitting, code-quality, automation, safety]
  requires: codebase-analyzer
---

# Component Refactorer

## Overview
An intelligent code refactoring tool that reads the `CODEBASE_AUDIT.md` from Skill 1 (Codebase Analyzer) and applies automated fixes, splits complex components, extracts design patterns, and performs safe code transformations. Uses a hybrid approach: auto-applies safe changes, asks for confirmation on risky ones.

## What This Skill Does

This skill takes action on findings from the Codebase Analyzer:

1. **Automated Fixes**: Adds loading states, error handling, accessibility attributes
2. **Component Splitting**: Breaks down complex components into smaller, maintainable pieces
3. **Design System Extraction**: Identifies repeated patterns and creates reusable components
4. **Migration Assistance**: Converts class → functional components, Pages Router → App Router
5. **Performance Optimization**: Adds memoization, code splitting, lazy loading
6. **Accessibility Enhancement**: Adds ARIA labels, keyboard navigation, focus management
7. **Code Quality Improvements**: Fixes prop drilling, removes code duplication, optimizes re-renders

**Safety Features:**
- Creates automatic backups before changes
- Shows diffs for review
- Validates changes don't break syntax
- Provides rollback capability
- Hybrid mode: auto-applies safe changes, asks for risky ones

## Prerequisites

**Required:**
- Skill 1 (Codebase Analyzer) must have been run first
- `CODEBASE_AUDIT.md` must exist in the workspace
- Codebase must be accessible (uploaded or in workspace)

**Optional:**
- Git repository (for better backup/rollback)
- Test suite (for validation after changes)

## How to Use This Skill

### Trigger
```
"Use component refactorer skill"
"Refactor my components"
"Apply audit improvements"
"Fix the issues found in audit"
```

### Hybrid Safety Mode

**Auto-Applied (Safe Changes):**
- Adding loading states (no logic change)
- Adding error handling try-catch blocks
- Adding ARIA labels and accessibility attributes
- Formatting and import organization
- Adding TypeScript types to existing code
- Adding PropTypes or JSDoc comments
- Fixing console.log removals

**Asks for Confirmation (Risky Changes):**
- Splitting components (structural change)
- Extracting hooks or utilities
- Changing state management patterns
- Modifying API calls or data flow
- Deleting code or files
- Refactoring complex logic
- Migration tasks (class → functional, etc.)

## Interactive Workflow

### Step 1: Load Audit Report
The skill looks for CODEBASE_AUDIT.md and shows a summary of issues found

### Step 2: Issue Selection
User can choose to:
1. Fix all issues automatically (with confirmations for risky changes)
2. Select specific issues to fix
3. Fix by priority level (e.g., only Critical + High)
4. Focus on specific categories (e.g., only Performance issues)

### Step 3: Backup Creation
Creates backups before making any changes:
1. Copy all files to .backups/[timestamp]/
2. Create git stash (if repo detected)

### Step 4: Apply Changes
Applies changes with progress updates:
- Auto-safe changes applied immediately
- Risky changes show diff and ask for confirmation
- Real-time validation after each change

### Step 5: Validation
Runs validation checks:
1. Syntax validation (TypeScript/ESLint)
2. Import validation (check for broken imports)
3. Running linter (ESLint, Prettier)
4. Optional: Run tests

## Refactoring Capabilities

### 1. Automated Error Handling
Detects API calls without error handling and wraps them in try-catch blocks with proper error state management.

### 2. Adding Loading States
Finds async operations without loading indicators and adds loading state with spinner/skeleton components.

### 3. Component Splitting
Analyzes complex components and splits them into focused sub-components based on logical boundaries (view/edit/actions).

### 4. Extracting Custom Hooks
Identifies duplicate patterns across components and extracts them into reusable custom hooks.

### 5. Fixing Prop Drilling
Detects deep prop drilling (4+ levels) and converts to Context API pattern.

### 6. Design System Extraction
Finds repeated UI patterns (buttons, inputs, cards) and creates unified design system components.

### 7. Performance Optimizations
- Adds React.memo to expensive components
- Implements code splitting with lazy loading
- Optimizes re-renders with useMemo/useCallback

### 8. Accessibility Enhancements
- Adds ARIA labels to icon buttons
- Implements keyboard navigation
- Adds focus management
- Ensures proper semantic HTML

### 9. Migration Assistance
- Converts class components to functional components
- Migrates Pages Router to App Router (Next.js)
- Updates deprecated patterns

## Safety Validations

### 1. Syntax Validation
After each change:
- Parse file with TypeScript compiler
- Check for syntax errors
- Verify imports resolve
- Ensure valid JSX

### 2. Import Validation
After refactoring:
- Scan all files for broken imports
- Check for circular dependencies
- Verify named vs default exports
- Ensure correct paths

### 3. Type Checking (TypeScript)
After changes:
- Run tsc --noEmit
- Report type errors
- Suggest fixes

## Rollback System

**Automatic Backup:**
Creates .backups/[timestamp]/ directory with:
- manifest.json (what was changed)
- Original files (.bak copies)
- git-stash-id.txt (Git stash reference)

**Rollback Command:**
```
skill2 rollback [timestamp]
```

Restores:
- All modified files
- Deletes created files
- Restores from git stash

## Configuration

Users can customize via `.component-refactorer-config.json`:

```json
{
  "safety": {
    "createBackups": true,
    "requireConfirmation": ["split", "extract", "migrate"],
    "autoApply": ["error-handling", "loading-states", "accessibility"],
    "dryRun": false
  },
  "codeStyle": {
    "useTypeScript": true,
    "useFunctionalComponents": true,
    "preferArrowFunctions": false,
    "importStyle": "named"
  },
  "refactoring": {
    "maxComplexityThreshold": 30,
    "minLinesForExtraction": 50,
    "propDrillingDepthLimit": 3
  },
  "testing": {
    "generateTests": true,
    "testFramework": "jest",
    "runAfterRefactor": false
  },
  "output": {
    "generateSummary": true,
    "verboseLogging": true,
    "showDiffs": true
  }
}
```

## Integration with Other Skills

### Skill 1 → Skill 2
Skill 1 generates CODEBASE_AUDIT.md → Skill 2 reads improvement tasks → Skill 2 applies refactorings

### Skill 2 → Skill 3
Skill 2 completes refactorings → Skill 3 updates documentation

### Skill 2 → Skill 5
Skill 2 makes changes → Skill 5 runs linter and formats code

### Skill 2 → Skill 6
Skill 2 completes refactorings → Skill 6 validates no regressions

## Best Practices

1. **Always run Skill 1 first** - Need audit report as input
2. **Review structural changes** - Component splits, extractions need validation
3. **Run tests after refactoring** - Use Skill 6 or manual testing
4. **Commit frequently** - After each major refactoring task
5. **Keep backups** - Don't delete .backups/ until changes validated
6. **Start with safe tasks** - Run auto-safe tasks first, risky ones after
7. **Validate imports** - Especially after file moves or renames
8. **Check bundle size** - After adding code splitting or new dependencies
9. **Review diffs** - For mass replacements
10. **Document changes** - Use Skill 3 to update documentation

## Limitations

- Cannot refactor minified/obfuscated code
- May struggle with highly dynamic code (eval, dynamic imports)
- Doesn't handle CSS-in-JS refactoring (styled-components migrations)
- Limited support for advanced TypeScript patterns
- Cannot guarantee 100% functional equivalence (always test!)
- May need manual intervention for edge cases
