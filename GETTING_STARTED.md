# Getting Started with Codebase Intelligence System

Welcome! This guide will help you set up and use the Codebase Intelligence System in under 10 minutes.

## Table of Contents

- [What is This?](#what-is-this)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [First Run](#first-run)
- [Common Workflows](#common-workflows)
- [Understanding the Skills](#understanding-the-skills)
- [Configuration](#configuration)
- [Next Steps](#next-steps)

## What is This?

The Codebase Intelligence System is a collection of 7 Claude Code skills that automate your development workflow from code analysis to production-ready PRs.

**In one command, you can:**
- Analyze your entire codebase for issues
- Refactor complex code safely
- Update all documentation automatically
- Generate comprehensive PR descriptions
- Enforce code quality standards
- Validate changes with tests

## Prerequisites

Before you start, ensure you have:

1. **Claude Code** installed (version 0.1.0 or higher)
2. **Git** installed on your system
3. **Node.js** (if working with JavaScript/TypeScript projects)
4. **Python** (if working with Flask/Python projects)

**Supported project types:**
- React (with or without Next.js)
- Astro
- Flask
- Any combination of the above

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/aimonk2025/codebase-intelligence-system
cd codebase-intelligence-system
```

### Step 2: Install Skills in Claude Code

Copy the skills to your Claude Code skills directory:

**Windows:**
```bash
xcopy /E /I . "%USERPROFILE%\.claude\skills\codebase-intelligence-system"
```

**macOS/Linux:**
```bash
cp -r . ~/.claude/skills/codebase-intelligence-system
```

### Step 3: Verify Installation

Open Claude Code and check if skills are loaded:

```
"List my skills"
```

You should see all 7 skills:
- codebase-analyzer
- component-refactorer
- documentation-updater
- pr-description-generator
- code-quality-enforcer
- test-validator
- master-orchestrator

## First Run

### Quick Test (5 minutes)

Navigate to your project directory and run:

```
"Use codebase analyzer skill"
```

This will:
1. Scan your entire codebase
2. Identify components and their complexity
3. Generate a `CODEBASE_AUDIT.md` file
4. Show improvement recommendations

**What to expect:**
- Analysis completes in 3-5 minutes
- You'll get a detailed report of your codebase
- No files are modified (read-only analysis)

### Full Pipeline (20-30 minutes)

To run the complete workflow:

```
"Use master orchestrator skill"
```

Follow the prompts to:
1. Choose mode (Interactive recommended for first run)
2. Review findings at each step
3. Approve changes before they're applied
4. Get a comprehensive final report

## Common Workflows

### Workflow 1: Analyze Before Refactoring

Perfect when starting a new feature or fixing a bug area.

```
Step 1: "Use codebase analyzer skill"
Step 2: Review CODEBASE_AUDIT.md
Step 3: "Use component refactorer skill"
```

**Use this when:**
- Starting a new sprint
- Onboarding new team members
- Planning technical debt reduction

### Workflow 2: Documentation Sync

Keep docs in sync after code changes.

```
"Use documentation updater skill"
```

**Use this when:**
- After merging PRs
- Before releases
- When adding new components

### Workflow 3: Pre-Commit Quality Check

Ensure code quality before committing.

```
Step 1: "Use code quality enforcer skill"
Step 2: "Use test validator skill"
```

**Use this when:**
- Before creating PRs
- After refactoring
- During code reviews

### Workflow 4: Complete PR Preparation

End-to-end automation for production-ready code.

```
"Use master orchestrator skill"
```

**Use this when:**
- Preparing releases
- Major feature completion
- Before deployments

## Understanding the Skills

### Skill 1: Codebase Analyzer
**What:** Scans and analyzes your entire codebase
**Output:** `CODEBASE_AUDIT.md` with findings
**Time:** 3-5 minutes
**Safe:** Yes (read-only)

### Skill 2: Component Refactorer
**What:** Applies fixes from the audit
**Output:** Improved components with backups
**Time:** 5-10 minutes
**Safe:** Yes (creates backups)

### Skill 3: Documentation Updater
**What:** Updates JSDoc, README, CHANGELOG
**Output:** Synced documentation
**Time:** 2-4 minutes
**Safe:** Yes (preserves user content)

### Skill 4: PR Description Generator
**What:** Creates comprehensive PR descriptions
**Output:** PR template or GitHub PR
**Time:** 1-2 minutes
**Safe:** Yes (generates only)

### Skill 5: Code Quality Enforcer
**What:** Runs linters, formatters, type checks
**Output:** Quality report and formatted code
**Time:** 1-3 minutes
**Safe:** Yes (auto-fix safe issues)

### Skill 6: Test Validator
**What:** Runs tests and coverage analysis
**Output:** Test report with diagnostics
**Time:** 5-15 minutes
**Safe:** Yes (read-only)

### Skill 7: Master Orchestrator
**What:** Runs Skills 1-6 in sequence
**Output:** Complete pipeline report
**Time:** 15-30 minutes
**Safe:** Yes (with confirmations)

## Configuration

### Basic Configuration

Each skill can be customized with a config file in your project root.

**Example: `.codebase-analyzer-config.json`**
```json
{
  "include": ["src/**/*.tsx", "src/**/*.ts"],
  "exclude": ["**/*.test.tsx", "node_modules/**"],
  "complexityThreshold": 15,
  "reportFormat": "markdown"
}
```

### Common Settings

**Skip certain checks:**
```json
{
  "skipTests": true,
  "skipLinting": false
}
```

**Customize thresholds:**
```json
{
  "minCoverage": 80,
  "maxComplexity": 20,
  "maxFileSize": 500
}
```

**GitHub integration:**
```json
{
  "github": {
    "token": "your-github-token",
    "createPR": true,
    "addReviewers": true
  }
}
```

See individual `SKILL.md` files for complete configuration options.

## Next Steps

### After Your First Run

1. **Review the audit report** - Check `CODEBASE_AUDIT.md` for insights
2. **Prioritize improvements** - Focus on high-impact issues first
3. **Configure for your project** - Create config files for your needs
4. **Set up CI/CD** - Integrate skills into your pipeline
5. **Join the community** - Share feedback and learn from others

### Advanced Usage

**Create custom workflows:**
```
"Run codebase analyzer, then documentation updater"
```

**Target specific areas:**
```
"Analyze only the components in src/features/auth"
```

**Generate reports:**
```
"Create a quality report for this sprint"
```

### Integration Examples

**Pre-commit hook:**
```bash
#!/bin/sh
claude-code --skill code-quality-enforcer
claude-code --skill test-validator
```

**GitHub Actions:**
```yaml
- name: Run Codebase Intelligence
  run: |
    claude-code --skill master-orchestrator --mode auto
```

## Troubleshooting

### Skill not found
**Problem:** "Skill codebase-analyzer not found"
**Solution:** Verify installation in `~/.claude/skills/` directory

### Configuration not loading
**Problem:** Config file ignored
**Solution:** Ensure file is in project root and named correctly

### GitHub token issues
**Problem:** "GitHub authentication failed"
**Solution:** Set `GITHUB_TOKEN` environment variable or add to config

### Test failures
**Problem:** Tests fail after refactoring
**Solution:** Check `backups/` folder and restore if needed

### Performance issues
**Problem:** Analysis takes too long
**Solution:** Use `exclude` patterns to skip large directories

## Getting Help

- **Documentation:** See `README.md` and individual `SKILL.md` files
- **Issues:** Report bugs at https://github.com/aimonk2025/codebase-intelligence-system/issues
- **Examples:** Check `references/` folders in each skill directory

## Quick Reference Card

```
SKILL                          COMMAND                              TIME
-------------------------------------------------------------------------
Analyze codebase              "Use codebase analyzer"              3-5 min
Refactor components           "Use component refactorer"           5-10 min
Update documentation          "Use documentation updater"          2-4 min
Generate PR description       "Use pr description generator"       1-2 min
Check code quality            "Use code quality enforcer"          1-3 min
Run tests                     "Use test validator"                 5-15 min
Full pipeline                 "Use master orchestrator"            15-30 min
```

---

**Ready to transform your codebase?** Start with `"Use codebase analyzer skill"` and let the intelligence guide you!

**Questions?** Check the [README](README.md) or open an issue on GitHub.
