---
name: master-orchestrator
description: Ultimate automation skill that orchestrates all 6 codebase preparation skills in an intelligent workflow. Runs analysis, refactoring, documentation, PR creation, quality checks, and test validation in sequence with smart decision points, progress tracking, and error recovery. Use when user asks to "prepare my codebase for PR", "analyze and fix everything", "get my code production-ready", or "run the full pipeline".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: orchestration
  tags: [orchestration, automation, pipeline, workflow, end-to-end]
  requires: [codebase-analyzer, component-refactorer, documentation-updater, pr-description-generator, code-quality-enforcer, test-validator]
---

# Master Orchestrator

## Overview
The ultimate automation skill that orchestrates all 6 codebase preparation skills in an intelligent, cohesive workflow. Runs analysis, refactoring, documentation, PR creation, quality checks, and test validation in sequence with smart decision points, progress tracking, and error recovery.

## What This Skill Does

This skill is the command center that:

1. **Orchestrates All Skills**: Runs Skills 1-6 in optimal sequence
2. **Intelligent Decision Making**: Asks for confirmation at critical points
3. **Progress Tracking**: Real-time status updates across all phases
4. **Error Recovery**: Handles failures gracefully with rollback options
5. **Smart Skipping**: Skips unnecessary steps based on context
6. **Session Management**: Saves state, allows pause/resume
7. **Reporting**: Generates comprehensive session report
8. **One-Command Deploy**: From analysis to PR-ready in one go

**The Complete Pipeline:**
```
analyze → refactor → document → PR → quality → tests → DONE
```

## How to Use This Skill

### Trigger

**Simple Commands:**
```
"Prepare my codebase for PR"
"Analyze and fix everything"
"Get my code production-ready"
"Run the full pipeline"
"Orchestrate my codebase"
"Use master orchestrator skill"
```

## Workflow Modes

### Mode 1: Fully Automated
Minimal confirmations, auto-applies all safe changes.
Estimated time: 15-20 minutes

### Mode 2: Interactive (Default)
Asks for confirmation at each major step.
User controls what gets fixed.
Estimated time: 25-35 minutes

### Mode 3: Custom
User selects which skills to run.
Flexible workflow for specific needs.

## The Six-Phase Pipeline

### Phase 1: Analysis (Skill 1)
**Duration:** 3-5 minutes

**Actions:**
- Analyzes entire codebase structure
- Generates CODEBASE_AUDIT.md
- Identifies improvement tasks
- Calculates complexity scores

**Output:**
- Audit report
- Component inventory
- Issue list (Critical, High, Medium, Low)

**Decision Point:**
"Proceed with refactoring? (yes/no/skip/abort)"

### Phase 2: Refactoring (Skill 2)
**Duration:** 5-10 minutes

**Actions:**
- Creates automatic backup
- Applies fixes from audit
- Splits complex components
- Extracts reusable patterns
- Optimizes performance

**Output:**
- Modified files
- New components
- Backup location
- Complexity reduction metrics

**Decision Point:**
"Auto-update docs based on refactoring? (yes/no/skip)"

### Phase 3: Documentation (Skill 3)
**Duration:** 2-4 minutes

**Actions:**
- Updates JSDoc comments
- Maintains README.md
- Generates CHANGELOG entry
- Creates component catalog
- Updates architecture diagrams

**Output:**
- Documentation files
- CHANGELOG version
- Component docs

**Decision Point:**
"Generate PR description? (yes/no/skip)"

### Phase 4: PR Description (Skill 4)
**Duration:** 1-3 minutes

**Actions:**
- Analyzes all changes
- Generates PR description
- Calculates impact metrics
- Suggests reviewers
- Optionally creates GitHub PR

**Output:**
- PR description
- Impact analysis
- Reviewer suggestions
- GitHub PR link (optional)

**Decision Point:**
"Run quality checks before marking PR ready? (yes/no/skip)"

### Phase 5: Code Quality (Skill 5)
**Duration:** 1-2 minutes

**Actions:**
- Runs ESLint with auto-fix
- Formats with Prettier
- Type-checks with TypeScript
- Organizes imports
- Validates code quality

**Output:**
- Formatted files
- Lint report
- Quality score (0-100)
- Fixed issues count

**Decision Point:**
"Run tests to ensure nothing broke? (yes/no/skip)"

### Phase 6: Test Validation (Skill 6)
**Duration:** 5-15 minutes

**Actions:**
- Smart test selection
- Runs unit tests
- Checks coverage
- Validates no regressions
- Optionally runs E2E tests

**Output:**
- Test results
- Coverage report
- Test quality score
- Failure diagnostics (if any)

**Final:**
"Pipeline complete! Ready for PR merge."

## Progress Tracking

Real-time progress bar with percentages:

```
[████████████████░░░░░░░░░░░░] 17% - Analysis complete
[████████████████████████████░░░░] 50% - Refactoring complete
[████████████████████████████████████░░] 67% - Documentation complete
[████████████████████████████████████████] 83% - PR ready
[████████████████████████████████████████████] 92% - Quality validated
[████████████████████████████████████████████████] 100% - COMPLETE
```

## Error Recovery

### Automatic Backups
Before Phase 2 (Refactoring):
- Creates .backups/[timestamp]/
- Saves manifest.json
- Git stash (if repository)

### Rollback Options
If any phase fails:
```
Error in Phase 2: Refactoring failed

Options:
1. Retry phase
2. Skip phase and continue
3. Rollback to backup
4. Abort pipeline

Your choice? (1-4)
```

### Session Persistence
Pipeline can be paused and resumed:
```
Saving session state...
Session ID: orchestrator-20260119-143052

Resume later with:
"Resume orchestrator session orchestrator-20260119-143052"
```

## Smart Skipping

Automatically skips phases when:
- No changes detected (e.g., docs already up-to-date)
- Prerequisites not met (e.g., no test files)
- User explicitly skipped
- Already completed in previous run

Example:
```
Phase 3: Documentation Update
Detecting changes... No documentation changes needed
✓ Skipping (docs already current)
```

## Final Report

Comprehensive session summary:

```markdown
# Orchestration Complete

## Session Summary
- Duration: 28m 43s
- Phases completed: 6/6
- Status: SUCCESS

## Phase Results
| Phase              | Status | Duration |
|--------------------|--------|----------|
| Analysis           | ✓      | 4m 12s   |
| Refactoring        | ✓      | 8m 34s   |
| Documentation      | ✓      | 3m 45s   |
| PR Description     | ✓      | 2m 18s   |
| Code Quality       | ✓      | 1m 32s   |
| Test Validation    | ✓      | 8m 22s   |

## Key Metrics

### Codebase Health
- Before: 64/100
- After: 95/100
- Improvement: +31 points (+48%)

### Complexity
- Before: Average 24
- After: Average 15
- Reduction: -37%

### Code Quality
- ESLint errors: 12 → 0
- TypeScript errors: 5 → 0
- Quality score: 95/100

### Test Coverage
- Before: 76%
- After: 84%
- Improvement: +8%

### Changes Made
- Files modified: 12
- Components split: 3
- New components: 2
- Docs updated: 15
- Tests passing: 97/97

## Deliverables
✓ CODEBASE_AUDIT.md
✓ Refactored components
✓ Updated documentation
✓ CHANGELOG v1.3.0
✓ PR description
✓ GitHub PR #456 (Draft)
✓ Quality score: 95/100
✓ All tests passing

## Next Steps
1. Review PR description
2. Test manually if needed
3. Mark PR as ready for review
4. Merge when approved
```

## Configuration

Users can customize via `.master-orchestrator-config.json`:

```json
{
  "mode": "interactive",
  "phases": {
    "analysis": {
      "enabled": true,
      "depth": "full"
    },
    "refactoring": {
      "enabled": true,
      "autoApply": ["safe-changes"],
      "requireConfirmation": ["split", "extract"]
    },
    "documentation": {
      "enabled": true,
      "autoUpdate": true
    },
    "prDescription": {
      "enabled": true,
      "createGitHubPR": false,
      "assignReviewers": true
    },
    "codeQuality": {
      "enabled": true,
      "autoFix": true,
      "qualityThreshold": 80
    },
    "testValidation": {
      "enabled": true,
      "smartMode": true,
      "runE2E": false,
      "coverageThreshold": 80
    }
  },
  "errorHandling": {
    "createBackups": true,
    "allowRollback": true,
    "continueOnError": false,
    "retryCount": 1
  },
  "session": {
    "saveState": true,
    "allowPause": true,
    "allowResume": true
  },
  "reporting": {
    "verbose": true,
    "generateReport": true,
    "reportFile": "orchestration-report.md"
  }
}
```

## Workflow Examples

### Example 1: Quick Fix
```
User: "Prepare my codebase for PR - full auto"

Orchestrator runs all 6 phases automatically
Duration: 16 minutes
Output: PR ready, all tests passing
```

### Example 2: Custom Workflow
```
User: "Run only analysis and documentation"

Orchestrator: "Custom mode activated. Selected phases:
- Phase 1: Analysis
- Phase 3: Documentation

Proceed? (yes/no)"

User: "yes"

Orchestrator runs only selected phases
Duration: 7 minutes
```

### Example 3: Resume After Pause
```
User: "Pause"

Orchestrator: "Session paused at Phase 3
Session ID: orchestrator-20260119-143052"

[Later...]

User: "Resume orchestrator-20260119-143052"

Orchestrator: "Resuming from Phase 3..."
```

## Integration with All Skills

### Skill 1 → Orchestrator
Provides audit findings for subsequent phases

### Orchestrator → Skill 2
Passes audit findings for refactoring

### Orchestrator → Skill 3
Triggers doc updates after refactoring

### Orchestrator → Skill 4
Aggregates changes for PR description

### Orchestrator → Skill 5
Ensures quality before PR

### Orchestrator → Skill 6
Validates no regressions

## Best Practices

1. **Run full pipeline** before major PRs
2. **Use interactive mode** for first-time runs
3. **Review backups** before rollback
4. **Save session state** for long workflows
5. **Check final report** for completeness
6. **Verify PR description** before creating
7. **Run in CI** for automated validation
8. **Monitor progress** for time estimates
9. **Pause when needed** for complex decisions
10. **Keep configs updated** for team consistency

## Limitations

- Cannot handle merge conflicts automatically
- Requires all 6 skills to be properly configured
- May take 15-35 minutes for large codebases
- Cannot understand complex business logic without context
- GitHub integration requires token with proper permissions
- Session resume requires saved state files
- Rollback only works if backups were created

## Success Criteria

Pipeline succeeds when:
- All phases complete without errors
- Code quality score ≥ 80
- Test coverage meets threshold
- All tests passing
- PR description generated
- No critical issues remaining

