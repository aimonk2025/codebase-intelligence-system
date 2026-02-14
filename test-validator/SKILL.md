---
name: test-validator
description: Comprehensive test validation tool that runs unit tests, integration tests, E2E tests, checks code coverage, analyzes test quality, and provides intelligent fix suggestions for failures. Ensures code changes don't break existing functionality. Use when user asks to "run tests", "validate changes with tests", "check test coverage", "run unit tests", or "test my code".
license: MIT
metadata:
  author: Codebase Intelligence System
  version: 1.0.0
  category: testing
  tags: [testing, jest, cypress, playwright, coverage, quality, validation]
  requires: code-quality-enforcer
---

# Test Validator

## Overview
A comprehensive test validation tool that runs unit tests, integration tests, E2E tests, checks code coverage, analyzes test quality, and provides intelligent fix suggestions for failures. Ensures code changes don't break existing functionality before PR creation.

## What This Skill Does

This skill validates code quality through testing:

1. **Test Detection**: Auto-finds Jest, Vitest, Cypress, Playwright, Mocha
2. **Smart Test Running**: Runs only relevant tests based on changed files
3. **Coverage Analysis**: Checks coverage thresholds and gaps
4. **Failure Diagnostics**: Detailed error analysis with fix suggestions
5. **Performance Testing**: Identifies slow tests
6. **Test Quality Scoring**: Rates test comprehensiveness
7. **Visual Regression**: Screenshot comparison (if configured)
8. **CI Integration**: Mimics CI environment locally
9. **Auto-Fix Suggestions**: AI-powered fix recommendations

**Intelligence:**
- Runs related tests when files change
- Skips unchanged test suites
- Parallel execution for speed
- Failure grouping and analysis
- Context-aware fix suggestions

## Prerequisites

**Required:**
- Test framework installed (Jest, Vitest, etc.)
- At least one test file

**Optional:**
- Coverage tool (nyc, c8, Istanbul)
- E2E framework (Cypress, Playwright)
- CI configuration (for comparison)

**Auto-detects:**
- Test framework from package.json
- Test scripts from package.json
- Coverage configuration
- Test file patterns

## How to Use This Skill

### Trigger

**Automatic (after Skill 5):**
```
[Skill 5 completes code quality checks]
↓
Skill 6: "Run tests to validate changes? (yes/no)"
```

**Manual:**
```
"Use test validator skill"
"Run tests"
"Validate my changes with tests"
"Check test coverage"
"Run unit tests"
```

## Test Framework Support

### Jest
- Snapshot testing
- Coverage reporting
- Watch mode
- Parallel execution
- Mock functions

### Vitest
- Vite-powered (fast)
- Jest-compatible API
- UI mode
- Browser mode

### Cypress
- E2E tests
- Component tests
- Interactive mode
- Screenshots/videos

### Playwright
- Multi-browser support
- Parallel execution
- Trace viewer
- Screenshots/videos

## Smart Test Selection

Analyzes changed files and runs only related tests:

**Algorithm:**
```
Changed files → Direct tests → Dependent tests → Integration tests → Related tests

Example:
UserProfile.tsx changed
→ UserProfile.test.tsx (direct)
→ Dashboard.test.tsx (imports UserProfile)
→ UserFlow.test.tsx (integration)
→ 7 tests vs 89 total (92% reduction)
```

## Coverage Analysis

### Threshold Checking
Enforces coverage thresholds:
- Statements: 80%
- Branches: 75%
- Functions: 80%
- Lines: 80%

### Uncovered Code Detection
Shows exact uncovered lines with code context and generates missing tests automatically.

### Coverage Trends
Tracks coverage changes over time to ensure continuous improvement.

## Test Quality Scoring

Calculates score (0-100) based on:

```
score = 0

# Coverage (25 points)
score += (coverage_percent / 100) * 25

# Assertion density (20 points)
score += min(assertions_per_test * 10, 20)

# Test isolation (15 points)
score += no_shared_state ? 15 : (partial_isolation ? 10 : 5)

# Flaky tests (15 points)
score += 15 - (flaky_test_count * 5)

# Performance (15 points)
score += avg_test_time < 0.2s ? 15 : (avg_test_time < 0.5s ? 10 : 5)

# Maintenance (10 points)
score += no_duplication ? 10 : 5

# Rating
90-100: Excellent
80-89: Good
70-79: Fair
60-69: Poor
<60: Needs Work
```

## Failure Diagnostics

### Error Classification
Categorizes errors and provides context-aware fixes:
- TypeError: Null/undefined access
- AssertionError: Expected vs received mismatch
- TimeoutError: Async operation issues
- SnapshotError: UI changes

### Stack Trace Analysis
Analyzes stack traces to identify root causes and suggests fixes with high confidence.

### Auto-Fix Suggestions
Pattern recognition suggests fixes:
- Optional chaining for null access
- waitFor for async operations
- Mock implementations for API calls
- Snapshot updates for UI changes

## Performance Analysis

### Slow Test Detection
Identifies tests taking >1s and suggests optimizations:
- Mock API calls
- Use shallow rendering
- Reduce test data
- Parallel execution

### Parallel Execution
Auto-detects CPU cores and runs tests in parallel for 3-4x speedup.

## Flaky Test Detection

Runs tests multiple times to detect unreliable tests and suggests fixes:
- Add waitFor for race conditions
- Disable animations
- Increase timeouts
- Fix timing dependencies

## Test Generation

Auto-generates tests for uncovered code:
- Analyzes function signatures
- Creates test cases for edge cases
- Generates mock data
- Adds assertions

## E2E Test Integration

Runs end-to-end tests with Cypress or Playwright:
- User flows
- Authentication
- Payment flows
- Admin operations

## CI/CD Simulation

Mimics CI environment:
- No watch mode
- Fail fast
- JUnit XML reports
- Exit codes for pass/fail

## Test Report

Generates comprehensive report:

```markdown
# Test Validation Report

## Summary
- Status: ALL PASSING
- Total: 97 tests
- Passed: 97
- Failed: 0
- Duration: 18.3 seconds

## Coverage
- Overall: 84.2% (Threshold: 80%)
- Statements: 86.3%
- Branches: 78.9%
- Functions: 84.1%
- Lines: 85.7%

## Test Quality
- Score: 88/100 - Good
- Strengths: Good coverage, fast execution
- Areas for improvement: 2 flaky tests

## Performance
- Average: 0.19s per test
- Slow tests: 3 (>1s)
- Optimization potential: ~7 seconds

## Recommendations
1. All tests passing - Ready for PR
2. Optimize 3 slow tests
3. Fix 2 flaky tests
```

## Configuration

Users can customize via `.test-validator-config.json`:

```json
{
  "framework": "jest",
  "modes": {
    "smart": true,
    "parallel": true,
    "watchMode": false
  },
  "coverage": {
    "enabled": true,
    "threshold": 80,
    "reportFormats": ["text", "lcov", "html"]
  },
  "e2e": {
    "enabled": true,
    "framework": "cypress",
    "runByDefault": false
  },
  "performance": {
    "slowTestThreshold": 1000,
    "warnOnSlowTests": true,
    "detectFlaky": true
  },
  "autoFix": {
    "updateSnapshots": "ask",
    "generateTests": true,
    "fixSimpleErrors": true
  }
}
```

## Integration with Other Skills

### Skill 5 → Skill 6
Code Quality Enforcer fixes issues → Test Validator ensures no regressions

### Skill 6 → Skill 4
Tests pass → PR Description includes test results and coverage

### Skill 2 → Skill 6
Refactoring complete → Tests validate no breaking changes

## Best Practices

1. **Run before commit** - Catch regressions early
2. **Use smart mode** - Faster feedback on changed code
3. **Maintain coverage** - Set and enforce thresholds
4. **Fix flaky tests** - Reliability matters for CI/CD
5. **Optimize slow tests** - Mock expensive operations
6. **Generate missing tests** - Fill coverage gaps automatically
7. **Update snapshots carefully** - Review visual changes
8. **Run E2E before releases** - Extra confidence for critical flows
9. **Track trends** - Monitor coverage improvements
10. **Automate in CI** - Run on every push

## Limitations

- Cannot write meaningful test logic automatically
- Generated tests may need manual refinement
- Flaky test detection requires multiple runs
- Visual regression requires external service integration
- E2E tests can be slow for large applications
- Cannot understand complex business logic without context

