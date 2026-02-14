---
name: pr-description-generator
description: Intelligent pull request description generator that analyzes code changes, refactorings, and documentation updates to create comprehensive, well-structured PR descriptions. Suggests reviewers, assesses risk, calculates impact metrics, and can optionally create draft PRs on GitHub. Use when user asks to "generate PR description", "create pull request", "prepare changes for PR", or "write PR summary".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: pr-automation
  tags: [pull-request, github, code-review, automation, documentation]
  requires: documentation-updater
---

# PR Description Generator

## Overview
An intelligent pull request description generator that analyzes code changes, refactorings, and documentation updates to create comprehensive, well-structured PR descriptions. Integrates with previous skills to provide complete context, suggests reviewers, assesses risk, and can optionally create draft PRs on GitHub.

## What This Skill Does

This skill creates professional PR descriptions by:

1. **Analyzing All Changes**: Code, tests, docs, configs from git diff or Skill 2/3 sessions
2. **Generating Structured Description**: Following team templates or best practices
3. **Categorizing Changes**: Refactoring, features, bug fixes, performance, docs
4. **Creating Test Checklist**: What needs testing based on changes
5. **Impact Analysis**: Bundle size, performance, breaking changes
6. **Suggesting Reviewers**: Based on file ownership and expertise
7. **Risk Assessment**: Low/Medium/High based on change scope
8. **Linking Context**: Issues, documentation, related PRs
9. **Optional GitHub Integration**: Create draft PR directly

**Integration:**
- Works standalone or after Skills 1-3
- Uses CHANGELOG from Skill 3
- Includes refactoring context from Skill 2
- References audit findings from Skill 1

## Prerequisites

**Required:**
- Git repository with changes to describe
- At least one commit or staged changes

**Optional:**
- Skill 2 session data (refactoring context)
- Skill 3 session data (documentation updates)
- GitHub token (for direct PR creation)
- CODEBASE_AUDIT.md (for issue references)

**Enhanced with:**
- Team PR template
- CODEOWNERS file (for reviewer suggestions)
- Previous PRs (for pattern learning)

## How to Use This Skill

### Trigger

**Automatic (after Skill 3):**
```
[Skill 3 completes documentation updates]
↓
Skill 4: "Generate PR description? (yes/no)"
```

**Manual:**
```
"Use PR description generator skill"
"Generate PR description"
"Create pull request description"
"Prepare my changes for PR"
```

## PR Description Structure

### Title
Generated from:
- Primary change type
- Most significant component/feature
- Concise action verb

Examples:
- "Refactor UserProfile component for better maintainability"
- "Add loading states and error handling to API calls"
- "Fix authentication bug and improve security"

### Summary
High-level overview including:
- What changed and why
- Primary motivation
- Key benefits

### Changes Made

Categorized by type:

**🔧 Refactoring**
- Split UserProfile into 3 focused components
- Extracted useForm custom hook
- Fixed prop drilling with Context API

**✨ Features**
- Added Button component to design system
- Implemented loading states for async operations

**🐛 Bug Fixes**
- Fixed missing error handling in API calls
- Resolved authentication redirect loop

**📝 Documentation**
- Updated README with new component list
- Added CHANGELOG v1.3.0
- Generated JSDoc for all components

**🧪 Testing**
- Added tests for UserProfileForm
- Improved coverage from 65% to 84%

### Impact Analysis

**Complexity Reduction**
- UserProfile: 35 → 12 (-65%)
- Dashboard: 28 → 18 (-35%)
- Overall: -37% average reduction

**Bundle Size**
- Before: 485 KB
- After: 487 KB
- Change: +2 KB (+0.4%)
- Reason: New Button component

**Performance**
- Lazy loading added to Dashboard
- React.memo added to ExpensiveList
- Expected improvement: 15-20% faster initial load

**Breaking Changes**
- None ✅
- All changes are backward compatible

### Test Plan

- [ ] Unit tests pass (97/97)
- [ ] E2E tests pass
- [ ] Manual testing on UserProfile page
- [ ] Test form submission flows
- [ ] Verify loading states appear
- [ ] Check error handling works
- [ ] Test on mobile viewport
- [ ] Verify accessibility with screen reader

### Review Checklist

For reviewers:

- [ ] Code follows project style guidelines
- [ ] Tests cover new functionality
- [ ] Documentation is updated
- [ ] No breaking changes introduced
- [ ] Performance impact is acceptable
- [ ] Security considerations addressed

### Reviewers

**Suggested reviewers** (based on file ownership):
- @alice (React components expert)
- @bob (Design system owner)
- @charlie (Architecture reviewer)

**Why these reviewers:**
- Modified files in /components (alice's area)
- Changes to design system (bob's expertise)
- Architectural changes to component structure (charlie reviews)

### Risk Assessment

**Risk Level: LOW**

**Why low risk:**
- All changes are additive (no deletions)
- Comprehensive test coverage (84%)
- Backward compatible
- Small bundle impact (+2KB)
- No breaking API changes

**Potential concerns:**
- New components need real-world testing
- Context API pattern is new to codebase

### Related Issues

- Closes #123 (UserProfile complexity too high)
- Addresses #156 (Missing loading states)
- Partially addresses #178 (Design system components)

### Deployment Notes

- No database migrations needed
- No environment variable changes
- Can be deployed independently
- Recommended: Deploy to staging first

### Screenshots

[If available, add before/after screenshots]

## Interactive Workflow

### Step 1: Change Analysis
Analyzes changes from:
- Git diff
- Skill 2/3 session data
- CHANGELOG.md
- CODEBASE_AUDIT.md

### Step 2: PR Type Selection
User selects:
1. Feature (new functionality)
2. Refactoring (code improvement)
3. Bug Fix (fixes an issue)
4. Performance (optimization)
5. Documentation (docs only)
6. Mixed (multiple types)

### Step 3: Description Generation
Generates structured PR description with all sections

### Step 4: Review and Edit
User can:
- Review generated description
- Make manual edits
- Add screenshots
- Adjust reviewer list

### Step 5: GitHub Integration (Optional)
- Creates draft PR on GitHub
- Assigns reviewers
- Adds labels
- Links issues

## Reviewer Suggestion Algorithm

Suggests reviewers based on:

1. **File Ownership** (CODEOWNERS file)
2. **Git History** (who modified these files most)
3. **Expertise Tags** (from team config)
4. **Availability** (recent PR activity)
5. **Workload Balance** (pending review count)

Example:
```
Files changed:
- src/components/UserProfile.tsx (alice: 45 commits, bob: 12 commits)
- src/components/ui/Button.tsx (bob: 23 commits, charlie: 8 commits)

Suggested reviewers:
1. alice (45% code ownership, React expert)
2. bob (35% code ownership, design system owner)
3. charlie (architecture reviewer for complex changes)
```

## Impact Calculation

### Complexity Impact
```
before_avg = sum(all_component_scores) / component_count
after_avg = sum(all_component_scores_after_refactor) / component_count
reduction = ((before_avg - after_avg) / before_avg) * 100
```

### Bundle Size Impact
```
Run: npm run build
Before: Extract bundle sizes from build output
After refactor: Run build again
Calculate diff and percentage change
```

### Performance Impact
Uses:
- Lighthouse scores (if available)
- Bundle analysis
- Component render profiling
- Lazy loading detection

## Configuration

Users can customize via `.pr-description-generator-config.json`:

```json
{
  "template": "default",
  "sections": {
    "summary": true,
    "changesByType": true,
    "impactAnalysis": true,
    "testPlan": true,
    "reviewChecklist": true,
    "screenshots": true,
    "deploymentNotes": true
  },
  "github": {
    "createDraftPR": true,
    "autoAssignReviewers": true,
    "addLabels": true,
    "linkIssues": true,
    "targetBranch": "main"
  },
  "reviewers": {
    "useCodeowners": true,
    "useGitHistory": true,
    "maxReviewers": 3,
    "balanceWorkload": true
  },
  "impact": {
    "calculateComplexity": true,
    "analyzeBundleSize": true,
    "checkPerformance": false,
    "detectBreakingChanges": true
  },
  "formatting": {
    "useEmojis": true,
    "includeTableOfContents": false,
    "markdownStyle": "github"
  }
}
```

## GitHub Integration

### Creating Draft PR

Requires GitHub token with permissions:
- `repo` (full repository access)
- `workflow` (if PR modifies workflows)

Process:
1. Authenticates with GitHub API
2. Creates draft PR on target branch
3. Sets title and description
4. Assigns reviewers
5. Adds labels (refactoring, enhancement, etc.)
6. Links related issues
7. Returns PR URL

### Labels Applied

Based on change type:
- `refactoring` - Code improvements
- `enhancement` - New features
- `bug` - Bug fixes
- `documentation` - Doc updates
- `performance` - Performance improvements
- `breaking-change` - Breaking changes

## Integration with Other Skills

### Skill 1 → Skill 4
Codebase Analyzer findings → Referenced in PR description as "Addresses audit findings"

### Skill 2 → Skill 4
Refactoring changes → Detailed in "Changes Made" section

### Skill 3 → Skill 4
CHANGELOG entries → Included in PR description

### Skill 4 → Skill 5
PR created → Code Quality Enforcer validates before marking ready

## Best Practices

1. **Run after Skills 2 & 3** - Get complete context
2. **Review before creating PR** - AI-generated content needs human review
3. **Add screenshots** - Visual context helps reviewers
4. **Link issues** - Connect changes to requirements
5. **Update test plan** - Ensure comprehensive testing guidance
6. **Check reviewer suggestions** - Verify appropriate experts assigned
7. **Review impact metrics** - Ensure accuracy
8. **Add deployment notes** - Document any special considerations
9. **Use draft PRs** - Get early feedback
10. **Keep descriptions updated** - Edit if changes are added

## Limitations

- Cannot access private GitHub repos without token
- Reviewer suggestions based on git history (may not reflect current team)
- Impact metrics are estimates
- Cannot generate screenshots automatically
- May need manual editing for complex changes
- Limited to GitHub (no GitLab/Bitbucket yet)
