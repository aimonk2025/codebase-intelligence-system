# Workflow Examples

This document provides real-world examples of the Master Orchestrator in action.

---

## Example 1: Complete Pipeline (Interactive Mode)

### User Request
```
User: "Prepare my codebase for PR"
```

### Execution Timeline

```
[00:00] Master Orchestrator initialized
[00:05] Phase 1: Codebase Analysis started
[04:17] Phase 1: Complete - 36 issues found (3 critical, 8 high, 15 medium, 10 low)
[04:18] User: Proceed with refactoring? → Yes
[04:20] Phase 2: Component Refactorer started
[04:25] Backup created at .backups/2026-02-14_10-30/
[04:30] Refactoring: Split Dashboard component (complexity 35 → 12)
[04:45] User: Confirm component split? → Yes
[06:15] Refactoring: Split UserProfile component (complexity 28 → 10)
[06:20] User: Confirm component split? → Yes
[08:50] Refactoring: Add error handling to 12 API calls (auto-applied)
[10:45] Refactoring: Add loading states to 8 components (auto-applied)
[12:54] Phase 2: Complete - 12 files modified, 3 components split
[12:55] User: Update docs? → Yes
[12:57] Phase 3: Documentation Updater started
[13:45] Updated JSDoc for 12 files
[14:32] Generated CHANGELOG v1.3.0
[15:20] Updated README component list
[16:42] Phase 3: Complete
[16:43] User: Generate PR description? → Yes
[16:45] Phase 4: PR Description Generator started
[17:58] Analyzed changes from all phases
[18:45] Generated comprehensive PR description
[19:03] Phase 4: Complete - PR #456 created (Draft)
[19:04] User: Run quality checks? → Yes
[19:06] Phase 5: Code Quality Enforcer started
[19:38] Prettier: 11 files formatted
[19:52] ESLint: 5 errors fixed, 2 warnings remain
[20:14] TypeScript: All type checks passed
[20:38] Phase 5: Complete - Quality score 95/100
[20:39] User: Run tests? → Yes
[20:41] Phase 6: Test Validator started
[21:12] Smart mode: Running 22/97 tests (related to changes)
[25:34] All tests passing (22/22)
[26:15] Coverage: 84.2% (above 80% threshold)
[28:43] Phase 6: Complete

[28:43] ✅ PIPELINE COMPLETE - All 6 phases successful
```

### Final Report

```markdown
# Orchestration Complete

## Session Summary
- **Duration:** 28 minutes 43 seconds
- **Phases completed:** 6/6
- **Status:** SUCCESS ✅

## Improvements

### Codebase Health
- Before: 64/100
- After: 95/100
- **Improvement: +31 points (+48%)**

### Complexity Reduction
- Before average: 24
- After average: 15
- **Reduction: -37%**

### Code Quality
- ESLint errors: 12 → 0
- TypeScript errors: 5 → 0
- **Quality score: 95/100**

### Test Coverage
- Before: 76%
- After: 84%
- **Improvement: +8%**

## Deliverables
✅ CODEBASE_AUDIT.md
✅ 12 refactored files (3 components split)
✅ Updated documentation (README, CHANGELOG v1.3.0, JSDoc)
✅ PR #456 (Draft) with comprehensive description
✅ Quality score: 95/100
✅ All tests passing (97/97)

## Next Steps
1. Review PR description
2. Test manually if needed
3. Mark PR as ready for review
4. Merge when approved
```

---

## Example 2: Fully Automated Mode

### User Request
```
User: "Prepare my codebase for PR - full auto"
```

### Execution Timeline

```
[00:00] Master Orchestrator (Auto Mode) initialized
[00:02] Skipping confirmations for safe changes
[00:02] Will ask confirmation only for risky changes
[00:05] Phase 1: Analysis - Running...
[03:45] Phase 1: Complete - 24 issues found
[03:45] Phase 2: Refactoring - Running...
[04:00] Auto-applying: Error handling (12 files) ✓
[05:30] Auto-applying: Loading states (8 files) ✓
[06:15] Risky change detected: Split Dashboard component
[06:16] User: Confirm component split? → Yes
[08:45] Auto-applying: Import organization (15 files) ✓
[10:20] Phase 2: Complete
[10:20] Phase 3: Documentation - Auto-updating...
[12:45] Phase 3: Complete
[12:45] Phase 4: PR Description - Generating...
[14:30] Phase 4: Complete
[14:30] Phase 5: Quality - Running...
[15:45] Phase 5: Complete
[15:45] Phase 6: Tests - Running smart mode...
[18:30] Phase 6: Complete

[18:30] ✅ COMPLETE - 18m 30s (36% faster than interactive)
```

**Time saved: 10 minutes vs interactive mode**

---

## Example 3: Custom Workflow (Selected Skills)

### User Request
```
User: "Run only analysis and documentation"
```

### Configuration
```
Selected skills:
- ✅ Skill 1: Codebase Analyzer
- ❌ Skill 2: Component Refactorer (skipped)
- ✅ Skill 3: Documentation Updater
- ❌ Skill 4: PR Description Generator (skipped)
- ❌ Skill 5: Code Quality Enforcer (skipped)
- ❌ Skill 6: Test Validator (skipped)
```

### Execution Timeline

```
[00:00] Master Orchestrator (Custom Mode) initialized
[00:05] Phase 1: Analysis - Running...
[04:12] Phase 1: Complete
[04:12] Phase 2: Skipped (not selected)
[04:12] Phase 3: Documentation - Running...
[06:45] Phase 3: Complete
[06:45] Phases 4-6: Skipped

[06:45] ✅ COMPLETE - Selected phases only (7 minutes)
```

---

## Example 4: Error Recovery

### User Request
```
User: "Prepare my codebase for PR"
```

### Execution with Error

```
[00:00] Phase 1: Analysis - Running...
[04:00] Phase 1: Complete
[04:05] Phase 2: Refactoring - Running...
[04:10] Backup created at .backups/2026-02-14_14-30/
[06:30] ERROR: Refactoring failed - Syntax error in Dashboard.tsx

Orchestrator: "Error in Phase 2: Refactoring failed

Options:
1. Retry phase
2. Skip phase and continue
3. Rollback to backup
4. Abort pipeline

Your choice? (1-4)"

User: "3"

[06:35] Rolling back changes...
[06:40] Restored from .backups/2026-02-14_14-30/
[06:42] All files restored
[06:42] Git stash restored

Orchestrator: "Rollback complete. Files restored to pre-refactoring state.

Next steps:
1. Review error log
2. Fix syntax errors manually
3. Re-run pipeline

Would you like to see the error details? (yes/no)"

User: "yes"

Orchestrator: "
Error Details:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
File: components/Dashboard.tsx:45:12
Error: Unexpected token '}'

Cause: Auto-refactoring created invalid JSX syntax

Stack trace:
  at parseComponentSyntax (refactorer.ts:234)
  at splitComponent (refactorer.ts:156)
  at processComponent (refactorer.ts:89)

Suggested fix:
1. Manually review Dashboard.tsx:45
2. Fix syntax error
3. Re-run pipeline

Log saved to: .logs/orchestrator-error-2026-02-14_14-30.log
"
```

---

## Example 5: Pause and Resume

### Session Paused

```
[00:00] Phase 1: Analysis - Running...
[04:00] Phase 1: Complete
[04:05] Phase 2: Refactoring - Running...
[08:30] User: "Pause"

Orchestrator: "Pausing pipeline...
Saving session state...

Session paused at Phase 2 (60% complete)
Session ID: orchestrator-20260214-143052
Time elapsed: 8 minutes 30 seconds

To resume later:
'Resume orchestrator session orchestrator-20260214-143052'

Session saved to: .sessions/orchestrator-20260214-143052.json"
```

### Session Resumed (Later)

```
User: "Resume orchestrator-20260214-143052"

Orchestrator: "Resuming session orchestrator-20260214-143052...

Session info:
- Started: 2026-02-14 14:30:52
- Paused: 2026-02-14 14:39:22
- Duration so far: 8m 30s
- Progress: 60% (Phase 2 incomplete)

Resuming from Phase 2: Component Refactorer...

Continue? (yes/no)"

User: "yes"

[00:00] Phase 2: Resuming...
[02:15] Phase 2: Complete
[02:20] Phase 3: Documentation - Running...
[05:00] Phase 3: Complete
[05:05] Phase 4: PR Description - Running...
[06:50] Phase 4: Complete
[06:55] Phase 5: Quality - Running...
[08:10] Phase 5: Complete
[08:15] Phase 6: Tests - Running...
[14:30] Phase 6: Complete

[14:30] ✅ COMPLETE
Total time: 8m 30s (paused) + 14m 30s (resumed) = 23 minutes
```

---

## Example 6: Skipping Unnecessary Steps

### Intelligent Skip Detection

```
[00:00] Phase 1: Analysis - Running...
[04:00] Phase 1: Complete - No critical issues found
[04:05] Phase 2: Refactoring - Checking...

Orchestrator: "Phase 2 Analysis:
- No critical issues to fix
- No components exceed complexity threshold
- Code quality already high (88/100)

Recommendation: Skip refactoring

Proceed with refactoring anyway? (yes/skip)"

User: "skip"

[04:10] Phase 2: Skipped (no action needed)
[04:10] Phase 3: Documentation - Checking...
[04:15] No code changes detected
[04:15] Phase 3: Skipped (docs already current)
[04:15] Phase 4: Skipped (no changes to describe)
[04:15] Phase 5: Quality - Running...
[05:30] Phase 5: Complete - Quality score 92/100
[05:35] Phase 6: Tests - Running...
[12:45] Phase 6: Complete

[12:45] ✅ COMPLETE (fast track - 3 phases skipped)
Total time: 12m 45s

Summary:
- Codebase already in good shape
- Only ran quality checks and tests
- No changes made (nothing to commit)
```

---

## Example 7: First-Time User (Guided Mode)

### User Request
```
User: "I'm new to this. Help me prepare my code for PR."
```

### Guided Workflow

```
Orchestrator: "Welcome to Master Orchestrator! 👋

I'll guide you through preparing your code for PR.

This pipeline has 6 phases:
1. Analysis - Find issues in your code
2. Refactoring - Fix issues automatically
3. Documentation - Update docs automatically
4. PR Description - Generate PR description
5. Quality Check - Lint and format code
6. Tests - Validate no regressions

Estimated time: 25-35 minutes

I'll explain each step and ask for your approval before making changes.

Ready to start? (yes/explain-more)"

User: "yes"

[00:00] Phase 1: Codebase Analysis
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

What I'm doing:
- Reading all your components
- Measuring complexity
- Finding issues and improvements
- Generating a detailed audit report

This is read-only - I won't change anything yet.

Running... [████████████░░░░] 75%

[04:00] Analysis complete! Here's what I found:

📊 Your Codebase:
- 47 components analyzed
- Average complexity: 18 (target: <20) ✅
- 3 components need refactoring (complexity >20)

📝 Issues Found:
- 3 Critical (missing error handling)
- 5 High (complex components)
- 12 Medium (optimization opportunities)

Good news: Your code is mostly good! Just a few things to fix.

Full report saved to: CODEBASE_AUDIT.md

Next: I can automatically fix most of these issues.

Continue to Phase 2: Refactoring? (yes/show-issues-first/no)"

User: "show-issues-first"

Orchestrator: "Top Issues to Fix:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔴 CRITICAL
1. Missing error handling in fetchUser() calls (affects 3 files)
   Risk: App crashes if API fails
   Fix: Add try-catch blocks (auto-apply)

2. No loading states in async components (affects 5 files)
   Risk: Bad UX during loading
   Fix: Add skeleton loaders (auto-apply)

🟠 HIGH
3. Dashboard too complex (score: 35, target: <20)
   Risk: Hard to maintain and test
   Fix: Split into 3 components (needs confirmation)

4. UserProfile too complex (score: 28)
   Fix: Split into view + edit components

I can fix #1 and #2 automatically (safe changes).
I'll ask before fixing #3 and #4 (structural changes).

Proceed with fixes? (yes/no)"

[Workflow continues with clear explanations at each step...]
```

---

## Configuration Examples

### .master-orchestrator-config.json (Conservative)

```json
{
  "mode": "interactive",
  "confirmations": {
    "beforeEachPhase": true,
    "beforeRiskyChanges": true,
    "beforeSkipping": true
  },
  "errorHandling": {
    "pauseOnError": true,
    "autoRollback": false,
    "askForRetry": true
  },
  "phases": {
    "analysis": { "enabled": true },
    "refactoring": {
      "enabled": true,
      "autoApply": []
    },
    "documentation": { "enabled": true },
    "prDescription": { "enabled": true },
    "codeQuality": { "enabled": true },
    "testValidation": { "enabled": true }
  }
}
```

### .master-orchestrator-config.json (Aggressive)

```json
{
  "mode": "automated",
  "confirmations": {
    "beforeEachPhase": false,
    "beforeRiskyChanges": true,
    "beforeSkipping": false
  },
  "errorHandling": {
    "pauseOnError": false,
    "autoRollback": true,
    "maxRetries": 2
  },
  "phases": {
    "analysis": { "enabled": true },
    "refactoring": {
      "enabled": true,
      "autoApply": ["error-handling", "loading-states", "formatting", "imports"]
    },
    "documentation": {
      "enabled": true,
      "autoUpdate": true
    },
    "prDescription": {
      "enabled": true,
      "createGitHubPR": true
    },
    "codeQuality": {
      "enabled": true,
      "autoFix": true
    },
    "testValidation": {
      "enabled": true,
      "smartMode": true
    }
  }
}
```
