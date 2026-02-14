---
name: codebase-analyzer
description: Comprehensive codebase intelligence analyzer that performs deep analysis of React/Next.js/Astro frontend and Flask/Python backend projects. Generates detailed audit reports with component-level analysis, architecture insights, design system evaluation, and actionable improvement tasks. Use when user asks to "analyze my codebase", "audit the code", "find issues", or "generate codebase report".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: analysis
  tags: [codebase-analysis, code-quality, architecture, refactoring, audit]
---

# Codebase Analyzer

## Overview
A comprehensive codebase intelligence analyzer that performs deep analysis of React/Next.js/Astro frontend and Flask/Python backend projects. Generates detailed audit reports with component-level analysis, architecture insights, design system evaluation, and actionable improvement tasks.

## What This Skill Does

This skill analyzes codebases to provide:

1. **Deep Component Analysis**: Every component documented with props, state, side effects, data flow, design implementation, and quality metrics
2. **Architecture Mapping**: System diagrams, routing structure, state management patterns, authentication flows
3. **Design System Audit**: Color palettes, typography, component patterns, animation analysis, accessibility scores
4. **Dependency Intelligence**: Version compatibility, security vulnerabilities, bundle size impact, unused dependencies
5. **Improvement Roadmap**: Actionable tasks categorized by priority with code examples and effort estimates

**Output**: Generates `CODEBASE_AUDIT.md` with comprehensive documentation and Mermaid diagrams.

## Supported Technologies

### Frontend
- React (functional components, hooks, class components)
- Next.js (Pages Router, App Router, API routes)
- Astro (islands architecture, content collections)
- JavaScript animations (Framer Motion, GSAP, React Spring, CSS animations)
- Styling (Tailwind, CSS Modules, styled-components, inline styles)

### Backend
- Flask (blueprints, decorators, routing)
- Python libraries (SQLAlchemy, Celery, etc.)
- REST API patterns

## How to Use This Skill

### Trigger
User manually calls the skill:
```
"Use codebase analyzer skill"
"Analyze my codebase"
"Run codebase analysis"
"Audit my code"
```

### Interactive Workflow

The skill guides users through a stepwise analysis process:

**Step 1: Project Discovery**
- Detects codebase location (uploads or workspace)
- Identifies tech stack
- Counts files and components
- Asks for confirmation to proceed

**Step 2: Component Analysis**
- Offers analysis depth options (full, overview, selective)
- Analyzes each component's structure, functionality, and quality
- Streams progress during analysis

**Step 3: Architecture Analysis**
- Maps routing & navigation
- Analyzes API endpoints & data flow
- Examines state management patterns
- Checks authentication/authorization

**Step 4: Design System Audit**
- Extracts color palette and typography
- Analyzes component consistency
- Identifies animation implementations
- Checks accessibility patterns

**Step 5: Dependency Analysis**
- Lists dependencies with versions
- Runs security checks
- Analyzes bundle size impact
- Detects unused dependencies

**Step 6: Improvement Suggestions**
- Identifies performance issues
- Finds design inconsistencies
- Flags security concerns
- Suggests refactoring opportunities
- Generates prioritized task list

**Step 7: Report Generation**
- Creates CODEBASE_AUDIT.md
- Includes executive summary
- Adds Mermaid diagrams
- Provides code examples
- Generates improvement roadmap

## Component Analysis Specification

For each component, the skill documents:

### Basic Info
- File path & name
- Component type (Page, Layout, UI, Feature, Utility)
- Lines of code (total and effective)
- Dependencies (imports)

### Functional Analysis
- Primary purpose (1-2 sentence description)
- Props received (with TypeScript types if available)
- State managed (useState, useReducer, Context)
- Side effects (useEffect, API calls, subscriptions)
- Event handlers (onClick, onSubmit, etc.)

### Data Flow
- Parent components (who renders this)
- Child components (what this renders)
- API calls (which endpoints it hits)
- Data transformations (how it processes data)

### Design Implementation
- Styling approach (Tailwind, CSS modules, styled-components)
- Responsive behavior (breakpoints used)
- Animations (library, trigger points)

### Quality Metrics
- Complexity score (calculated from state, effects, props, conditionals)
- Reusability assessment (can it be a design system component?)
- Testing coverage (if test files exist)

## Complexity Score Algorithm

```
complexity_score = 0

# State complexity
complexity_score += len(useState_hooks) * 1
complexity_score += len(useReducer_hooks) * 2
complexity_score += len(context_consumed) * 1.5

# Side effects complexity
complexity_score += len(useEffect_hooks) * 2
complexity_score += async_operations_count * 1.5

# Props complexity
complexity_score += len(required_props) * 0.5
complexity_score += props_drilling_depth * 3

# Conditional rendering
complexity_score += conditional_returns_count * 1

# File size penalty
complexity_score += (lines_of_code / 100) * 0.5

# Rating
if complexity_score < 10: "Simple"
elif complexity_score < 20: "Moderate"
elif complexity_score < 30: "Complex"
else: "Very Complex - Consider refactoring"
```

## Component Type Classification

**Page Component:**
- Located in /pages or /app directory
- Exports default function
- May have getServerSideProps/getStaticProps (Next.js)

**Layout Component:**
- Named *Layout.tsx or contains "Layout" in name
- Wraps {children} prop
- Often in root or shared folders

**UI Component:**
- In /components/ui or /components/common
- Highly reusable (Button, Input, Card)
- Minimal/no API calls
- Simple state management

**Feature Component:**
- Business logic heavy
- Makes API calls
- Complex state management
- Named after feature (UserDashboard, CheckoutFlow)

**Utility Component:**
- Wrapper/HOC patterns
- Providers (ThemeProvider, AuthProvider)
- No visual rendering

## Audit Report Structure

### Section 1: Executive Summary
- Project overview (tech stack, size, complexity)
- Health score (0-100 based on findings)
- Top 3 critical issues
- Top 3 strengths

### Section 2: Technical Architecture
- System diagram (Mermaid)
- Routing structure
- State management approach
- Authentication flow

### Section 3: Component Inventory
- Component tree (Mermaid)
- Full component listing by type
- Detailed analysis for each component
- Relationship diagrams

### Section 4: Design System Audit
- Color palette analysis
- Typography system
- Component patterns
- Animation implementations
- Accessibility score

### Section 5: Code Quality
- Dependency health
- Security vulnerabilities
- Performance bottlenecks
- Code smells

### Section 6: Improvement Roadmap
Tasks categorized by priority:
- Critical (security, breaking issues)
- High (performance, UX issues)
- Medium (refactoring, optimization)
- Low (nice-to-haves, cleanup)

Each task includes:
- Description
- Effort estimate
- Impact assessment
- Current code example
- Suggested fix with code
- Files to modify

### Section 7: Appendix
- Full dependency list with versions
- Environment variables detected
- Configuration files found
- Deployment considerations

## Best Practices

1. **Always confirm** before starting analysis (project path, scope)
2. **Stream progress** to keep user informed
3. **Handle errors gracefully** and continue analysis
4. **Generate actionable tasks** not just observations
5. **Provide code examples** in improvement suggestions
6. **Use Mermaid diagrams** for visual clarity
7. **Categorize findings** by severity
8. **Estimate effort** for tasks realistically
9. **Link related issues** together
10. **Keep report navigable** with clear sections

## Limitations

- Cannot analyze minified/obfuscated code effectively
- May miss dynamic imports or runtime-generated code
- Complexity scores are estimates, not absolute measures
- Security checks limited to known vulnerabilities
- Best suited for standard project structures
