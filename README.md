# Codebase Intelligence System

A comprehensive suite of 7 Claude Code skills for automated codebase analysis, refactoring, documentation, PR generation, quality enforcement, and test validation. Transform your codebase from analysis to PR-ready in one intelligent workflow.

## Overview

The Codebase Intelligence System is a complete automation pipeline that helps you:

- **Analyze** your codebase for complexity, design patterns, and improvement opportunities
- **Refactor** complex components safely with automated backups and rollback
- **Document** code changes automatically with JSDoc, README, and CHANGELOG updates
- **Generate** comprehensive PR descriptions with impact analysis and reviewer suggestions
- **Enforce** code quality standards with linting, formatting, and type checking
- **Validate** changes with smart test execution and coverage analysis
- **Orchestrate** all skills in one seamless workflow from analysis to PR-ready

## Skills Included

### 1. Codebase Analyzer
**Category:** Analysis
**Description:** Performs deep analysis of React/Next.js/Astro frontend and Flask/Python backend projects

**What it does:**
- Component-level analysis with complexity scoring
- Architecture mapping with Mermaid diagrams
- Design system audit (colors, typography, patterns)
- Dependency intelligence and security checks
- Generates actionable improvement roadmap in `CODEBASE_AUDIT.md`

**Trigger phrases:**
- "analyze my codebase"
- "audit the code"
- "find issues"
- "generate codebase report"

---

### 2. Component Refactorer
**Category:** Refactoring
**Description:** Applies automated fixes, splits complex components, and performs safe code transformations

**What it does:**
- Reads `CODEBASE_AUDIT.md` from Skill 1
- Auto-applies safe changes (loading states, error handling, accessibility)
- Asks for confirmation on risky changes (component splitting, state management)
- Creates automatic backups before changes
- Validates syntax and imports after refactoring

**Trigger phrases:**
- "refactor my components"
- "apply audit improvements"
- "fix the issues found"
- "split complex components"

**Requires:** codebase-analyzer

---

### 3. Documentation Updater
**Category:** Documentation
**Description:** Automatically detects code changes and updates all relevant documentation

**What it does:**
- Updates JSDoc comments for components
- Maintains README.md component lists and feature documentation
- Generates CHANGELOG.md entries with semantic versioning
- Creates component catalog (Storybook-style docs)
- Updates architecture diagrams (Mermaid)
- Preserves user-written content in marked sections

**Trigger phrases:**
- "update documentation"
- "sync docs with code"
- "generate changelog"
- "update readme"

**Requires:** component-refactorer

---

### 4. PR Description Generator
**Category:** PR Automation
**Description:** Analyzes code changes and creates comprehensive, well-structured PR descriptions

**What it does:**
- Generates structured PR title and description
- Categorizes changes (refactoring, features, bug fixes, docs)
- Creates test checklist based on changes
- Calculates impact metrics (bundle size, complexity, performance)
- Suggests reviewers based on file ownership and git history
- Assesses risk level (Low/Medium/High)
- Optionally creates draft PR on GitHub with labels and reviewers

**Trigger phrases:**
- "generate PR description"
- "create pull request"
- "prepare changes for PR"
- "write PR summary"

**Requires:** documentation-updater

---

### 5. Code Quality Enforcer
**Category:** Quality
**Description:** Automated code quality enforcement with linting, formatting, and type checking

**What it does:**
- Auto-detects ESLint, Prettier, TypeScript, Stylelint configs
- Runs linters with auto-fix for safe changes
- Formats code with Prettier
- Type-checks with TypeScript
- Organizes and cleans imports
- Enforces custom quality rules (file size, complexity, naming)
- Calculates quality score (0-100) with detailed breakdown
- Generates quality report with fix suggestions

**Trigger phrases:**
- "lint my code"
- "format code"
- "check code quality"
- "run prettier"
- "fix eslint errors"
- "enforce quality standards"

**Requires:** pr-description-generator

---

### 6. Test Validator
**Category:** Testing
**Description:** Comprehensive test validation with smart execution and failure diagnostics

**What it does:**
- Auto-detects Jest, Vitest, Cypress, Playwright, Mocha
- Smart test selection (runs only tests related to changed files)
- Runs unit, integration, and E2E tests
- Checks code coverage against thresholds
- Identifies slow and flaky tests
- Provides intelligent failure diagnostics with fix suggestions
- Auto-generates missing tests for uncovered code
- Calculates test quality score
- Generates comprehensive test report

**Trigger phrases:**
- "run tests"
- "validate changes with tests"
- "check test coverage"
- "run unit tests"
- "test my code"

**Requires:** code-quality-enforcer

---

### 7. Master Orchestrator
**Category:** Orchestration
**Description:** Orchestrates all 6 skills in an intelligent end-to-end workflow

**What it does:**
- Runs Skills 1-6 in optimal sequence
- Real-time progress tracking with visual progress bar
- Intelligent decision points (asks for confirmation at critical steps)
- Error recovery with rollback options
- Smart skipping of unnecessary steps
- Session management (pause/resume support)
- Generates comprehensive final report with metrics

**Workflow:**
```
Analysis → Refactoring → Documentation → PR → Quality → Tests → DONE
```

**Modes:**
- **Fully Automated:** Minimal confirmations (15-20 min)
- **Interactive:** User controls each step (25-35 min)
- **Custom:** Select which skills to run

**Trigger phrases:**
- "prepare my codebase for PR"
- "analyze and fix everything"
- "get my code production-ready"
- "run the full pipeline"
- "orchestrate my codebase"

**Requires:** All skills (1-6)

---

## Installation

### Option 1: Clone this repository
```bash
git clone https://github.com/your-org/codebase-intelligence-system
cd codebase-intelligence-system
```

### Option 2: Install via Claude Code Plugin Manager
1. Open Claude Code
2. Go to Settings → Skills
3. Click "Install Plugin"
4. Search for "codebase-intelligence-system"
5. Click "Install"

## Quick Start

### Run Individual Skills

**Analyze your codebase:**
```
"Use codebase analyzer skill"
```

**Refactor components:**
```
"Use component refactorer skill"
```

**Update documentation:**
```
"Use documentation updater skill"
```

**Generate PR description:**
```
"Use pr description generator skill"
```

**Check code quality:**
```
"Use code quality enforcer skill"
```

**Run tests:**
```
"Use test validator skill"
```

### Run Complete Pipeline

**Interactive mode (recommended for first use):**
```
"Use master orchestrator skill"
```

**Fully automated mode:**
```
"Prepare my codebase for PR - full auto"
```

**Custom workflow:**
```
"Run only analysis and documentation"
```

## Workflow Examples

### Example 1: Full Pipeline
```
User: "Prepare my codebase for PR"

Master Orchestrator runs:
1. Analysis (4 min) → Generates CODEBASE_AUDIT.md
2. Refactoring (8 min) → Fixes 36 issues, splits 3 components
3. Documentation (3 min) → Updates README, CHANGELOG v1.3.0
4. PR Description (2 min) → Creates comprehensive PR description
5. Code Quality (1 min) → Lints, formats, quality score 95/100
6. Test Validation (8 min) → 97/97 tests passing, 84% coverage

Result: PR-ready in 26 minutes
```

### Example 2: Quick Analysis
```
User: "Analyze my codebase"

Codebase Analyzer:
- Analyzes 47 components
- Generates CODEBASE_AUDIT.md
- Identifies 36 improvement tasks
- Creates architecture diagrams

Result: Complete audit in 4 minutes
```

### Example 3: Documentation Only
```
User: "Update my documentation"

Documentation Updater:
- Updates JSDoc for 12 files
- Generates CHANGELOG v1.3.0
- Updates README component list
- Creates component catalog

Result: Docs synced in 3 minutes
```

## Configuration

Each skill can be customized with a config file:

- `.codebase-analyzer-config.json`
- `.component-refactorer-config.json`
- `.documentation-updater-config.json`
- `.pr-description-generator-config.json`
- `.code-quality-enforcer-config.json`
- `.test-validator-config.json`
- `.master-orchestrator-config.json`

See individual SKILL.md files for configuration options.

## Supported Technologies

### Frontend
- React (functional components, hooks, class components)
- Next.js (Pages Router, App Router, API routes)
- Astro (islands architecture, content collections)
- JavaScript animations (Framer Motion, GSAP, React Spring, CSS)
- Styling (Tailwind, CSS Modules, styled-components)

### Backend
- Flask (blueprints, decorators, routing)
- Python libraries (SQLAlchemy, Celery)
- REST API patterns

### Testing
- Jest, Vitest, Mocha (unit testing)
- Cypress, Playwright (E2E testing)
- Coverage tools (Istanbul, c8, nyc)

### Quality Tools
- ESLint, Stylelint (linting)
- Prettier (formatting)
- TypeScript (type checking)

### Version Control
- Git
- GitHub (PR creation, reviewer suggestions)

## Skill Dependencies

```
┌─────────────────────────────────────────────┐
│         Master Orchestrator (7)             │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Codebase Analyzer (1)              │   │
│  │         ↓                            │   │
│  │  Component Refactorer (2)           │   │
│  │         ↓                            │   │
│  │  Documentation Updater (3)          │   │
│  │         ↓                            │   │
│  │  PR Description Generator (4)       │   │
│  │         ↓                            │   │
│  │  Code Quality Enforcer (5)          │   │
│  │         ↓                            │   │
│  │  Test Validator (6)                 │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

Each skill can run independently, but they work best in sequence.

## Best Practices

1. **Start with analysis** - Run Skill 1 first to understand your codebase
2. **Use interactive mode** - Review changes before applying them
3. **Check backups** - Skill 2 creates backups before refactoring
4. **Review PRs** - Always review AI-generated PR descriptions
5. **Maintain configs** - Customize configs for your project needs
6. **Run full pipeline** - Use Skill 7 before major releases
7. **Track metrics** - Monitor quality and coverage improvements
8. **Keep docs updated** - Run Skill 3 after every code change
9. **Enforce quality** - Run Skill 5 before every commit
10. **Validate with tests** - Run Skill 6 to catch regressions

## Troubleshooting

### Issue: Skills not found
**Solution:** Ensure plugin is installed in `.claude/skills/` directory

### Issue: Skill dependencies not met
**Solution:** Run prerequisite skills first (e.g., Skill 1 before Skill 2)

### Issue: GitHub PR creation fails
**Solution:** Set GitHub token with `repo` permission

### Issue: Tests fail after refactoring
**Solution:** Use Skill 2's rollback feature to restore backup

### Issue: Quality checks fail
**Solution:** Review quality report and fix issues or adjust thresholds

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

- **Documentation:** See individual SKILL.md files in each skill directory
- **Issues:** Report bugs and request features on GitHub
- **Discussions:** Join community discussions for tips and best practices

## Changelog

### v1.0.0 (2026-02-14)
- Initial release
- 7 skills: Analysis, Refactoring, Documentation, PR Generation, Quality, Testing, Orchestration
- Support for React, Next.js, Astro, Flask codebases
- Comprehensive test frameworks integration
- GitHub PR automation
- Quality scoring and metrics

---

**Built with love for the Claude Code community**
