---
name: documentation-updater
description: Intelligent documentation maintenance tool that automatically detects code changes and updates all relevant documentation including README.md, JSDoc comments, CHANGELOG.md, API documentation, component catalogs, and architecture diagrams. Use when user asks to "update documentation", "sync docs with code", "generate changelog", or "update readme".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: documentation
  tags: [documentation, jsdoc, changelog, readme, diagrams, automation]
  requires: component-refactorer
---

# Documentation Updater

## Overview
An intelligent documentation maintenance tool that automatically detects code changes and updates all relevant documentation including README.md, JSDoc comments, CHANGELOG.md, API documentation, component catalogs, and architecture diagrams. Works standalone or as part of the skill pipeline after Skill 2 (Component Refactorer).

## What This Skill Does

This skill keeps documentation synchronized with your codebase:

1. **Detects Changes**: Compares current code with previous state (or git diff)
2. **Updates Component Docs**: JSDoc comments, prop descriptions, usage examples
3. **Maintains README**: Component lists, feature documentation, setup instructions
4. **Generates CHANGELOG**: Semantic versioning entries with detailed changes
5. **Updates API Docs**: Endpoint documentation when routes change
6. **Refreshes Architecture Diagrams**: Mermaid diagrams when structure changes
7. **Creates Component Catalog**: Storybook-style component documentation
8. **Updates Type Definitions**: TypeScript declaration files when APIs change

**Integration:**
- Triggered after Skill 2 refactorings
- Can run standalone on any codebase
- Detects manual code changes via git diff
- Updates docs incrementally or completely

## Prerequisites

**Required:**
- Accessible codebase (uploaded or in workspace)
- At least one documentation file (README.md, package.json, etc.)

**Optional:**
- Git repository (for change detection)
- Skill 2 refactoring session (for context on changes)
- Existing documentation structure (will create if missing)

**Enhanced with:**
- TypeScript (for better type documentation)
- Existing JSDoc comments (will improve them)
- CHANGELOG.md (will maintain it)

## How to Use This Skill

### Trigger

**Automatic (after Skill 2):**
```
[Skill 2 completes refactoring]
↓
Skill 3: "Detected 12 file changes. Update documentation? (yes/no)"
```

**Manual:**
```
"Use documentation updater skill"
"Update my documentation"
"Sync docs with code changes"
"Generate documentation for my project"
```

## Documentation Types

### 1. JSDoc Comments
Updates inline documentation for:
- Component props and types
- Function parameters and return values
- Usage examples
- Best practices notes
- Related components

### 2. README.md
Maintains:
- Component list (auto-generated table)
- Feature documentation
- Installation instructions
- API documentation
- Architecture overview

### 3. CHANGELOG.md
Generates semantic versioning entries:
- Version number (auto-incremented)
- Date
- Categorized changes (Added, Changed, Fixed, Removed)
- Breaking changes highlighted
- Migration guides

### 4. Component Catalog
Creates individual component docs:
- Component description
- Props table
- Usage examples
- Visual examples (if screenshots available)
- Related components
- Design notes

### 5. Architecture Diagrams
Updates Mermaid diagrams for:
- Component hierarchy
- Data flow
- API structure
- State management
- Authentication flow

### 6. API Documentation
Updates endpoint docs:
- Route paths
- HTTP methods
- Request/response schemas
- Authentication requirements
- Example requests

### 7. Type Definitions
Maintains TypeScript .d.ts files:
- Interface definitions
- Type exports
- Generic types
- Utility types

## Interactive Workflow

### Step 1: Change Detection
Detects changes via:
1. Skill 2 session data
2. Git diff
3. Full codebase scan

### Step 2: Documentation Scope Selection
User selects which docs to update:
- JSDoc comments only
- README.md only
- CHANGELOG only
- Component catalog
- All documentation

### Step 3: Documentation Generation
Generates updates for selected types:
- Shows preview of changes
- Asks for confirmation
- Applies updates
- Validates formatting

### Step 4: Review and Finalization
- Shows diff of changes
- Allows manual edits
- Validates links and references
- Stages files for commit

## CHANGELOG Generation

Follows semantic versioning:

```markdown
## [1.3.0] - 2026-01-19

### Added
- UserProfileView component for display-only mode
- UserProfileForm component for editing
- UserProfileActions component for user actions
- useForm custom hook for form handling

### Changed
- UserProfile component split into 3 focused components
- Reduced complexity from 35 to 12 (-65%)
- Improved component reusability

### Fixed
- Missing error handling in API calls
- No loading states on async operations
- Prop drilling depth reduced from 4 to 1

### Removed
- Legacy class component patterns
- Unused dependencies (moment.js)
```

## Component Catalog Format

Each component gets a markdown file:

```markdown
# Button Component

## Description
A reusable button component with variants, sizes, and loading states.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| variant | 'primary' \| 'secondary' \| 'danger' | 'primary' | Button style variant |
| size | 'sm' \| 'md' \| 'lg' | 'md' | Button size |
| loading | boolean | false | Shows loading spinner |
| disabled | boolean | false | Disables the button |

## Usage

```tsx
import Button from '@/components/ui/Button'

// Primary button
<Button variant="primary">Save</Button>

// Loading state
<Button loading>Processing...</Button>

// Danger button
<Button variant="danger">Delete</Button>
```

## Related Components
- Input
- Form
- Card
```

## JSDoc Format

Generates comprehensive JSDoc:

```typescript
/**
 * Button component with multiple variants and states
 *
 * @component
 * @example
 * ```tsx
 * <Button variant="primary" size="lg">Click me</Button>
 * ```
 *
 * @param {ButtonProps} props - Button properties
 * @param {('primary'|'secondary'|'danger')} props.variant - Button style variant
 * @param {('sm'|'md'|'lg')} props.size - Button size
 * @param {boolean} props.loading - Shows loading spinner when true
 * @param {boolean} props.disabled - Disables button interaction
 * @param {ReactNode} props.children - Button content
 *
 * @returns {JSX.Element} Rendered button component
 *
 * @see {@link Input} for form inputs
 * @see {@link Card} for container components
 */
export default function Button({ variant, size, loading, children }: ButtonProps) {
  // ...
}
```

## Preservation Rules

The skill preserves:
- Custom user-written content (marked sections)
- Manual edits in special comment blocks
- External links and references
- Custom formatting
- Code examples

Example:
```markdown
<!-- USER_CONTENT_START -->
This is my custom content that won't be overwritten
<!-- USER_CONTENT_END -->
```

## Configuration

Users can customize via `.documentation-updater-config.json`:

```json
{
  "update": {
    "jsdoc": true,
    "readme": true,
    "changelog": true,
    "componentCatalog": true,
    "apiDocs": true,
    "diagrams": true
  },
  "changelog": {
    "semanticVersioning": true,
    "autoIncrement": "minor",
    "includeBreakingChanges": true,
    "includeCommitLinks": true
  },
  "jsdoc": {
    "includeExamples": true,
    "includeRelatedComponents": true,
    "useTypeScript": true
  },
  "componentCatalog": {
    "outputDir": "docs/components",
    "includeScreenshots": false,
    "format": "markdown"
  },
  "preservation": {
    "preserveUserContent": true,
    "userContentMarkers": ["USER_CONTENT_START", "USER_CONTENT_END"]
  }
}
```

## Integration with Other Skills

### Skill 2 → Skill 3
Component Refactorer completes changes → Documentation Updater syncs all docs

### Skill 3 → Skill 4
Documentation updated → PR Description Generator includes changelog in PR

### Skill 1 → Skill 3
Codebase Analyzer findings → Documentation Updater adds improvement notes to README

## Best Practices

1. **Run after every refactoring** - Keep docs in sync
2. **Use git diff for detection** - Most accurate change tracking
3. **Review CHANGELOG entries** - Ensure version increments are correct
4. **Preserve user content** - Use comment markers for custom sections
5. **Update diagrams regularly** - Keep architecture current
6. **Generate examples** - Makes docs more useful
7. **Link related components** - Improves discoverability
8. **Validate links** - Ensure no broken references
9. **Use semantic versioning** - Follow industry standards
10. **Commit docs with code** - Never separate them

## Limitations

- Cannot understand business logic without context
- May need manual review for complex changes
- Screenshot generation requires external tools
- Some diagrams may need manual adjustment
- Custom documentation styles may not be preserved
- Limited support for non-standard doc formats
