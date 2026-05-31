# test-architect

A Claude Code skill for automated testing after development iterations — plan, execute, and produce trustworthy test reports for any project type.

## What it does

- **Incremental by default**: detects changed files via `git diff`, focuses tests on what actually changed and its impact radius
- **Three-layer model**: Code layer (lint/types/build/unit tests) → Functional layer (API/CLI/data flows) → Experience layer (Playwright screenshots + human checklist)
- **Review Gate (Step 4.5)**: after automated tests run, a stronger reviewer model (Opus via `advisor`) audits evidence quality and issues targeted re-test directives — prevents false-green results
- **Evidence-anchored**: every result must have machine-produced proof; unsupported claims are marked `⚠️未验证`, never "pass"
- **Fix proposals**: bugs found during testing trigger an immediate "want to fix this?" prompt — simple fixes applied directly, complex ones presented with options
- **Metrics JSON**: structured `run_*.json` per test run (schema_version=1), designed as a contract for a future cross-project dashboard

## Project types supported

| Type | Playbook |
|------|---------|
| Backend / Full-stack (incl. ToB enterprise apps) | `playbooks/backend-fullstack.md` |
| Frontend / Creative tools | `playbooks/frontend-creative.md` |
| Automation flows / Social media pipelines | `playbooks/automation-flow.md` |
| Games | `playbooks/game.md` |
| CLI tools | `playbooks/cli.md` |

## Structure

```
SKILL.md                     # Main control file — triggers, workflow, iron rules
playbooks/
  backend-fullstack.md       # Per-type testing strategy
  frontend-creative.md
  automation-flow.md
  game.md
  cli.md
templates/
  report-template.md         # Human-readable report format
  review-prompt.md           # Structured prompt for the reviewer model (Step 4.5)
  run-schema.json            # Locked metrics JSON schema (Discord dashboard contract)
```

## Installation

Copy the `test-architect/` directory to your Claude Code skills folder:

```bash
# macOS / Linux
cp -r test-architect ~/.claude/skills/

# Or clone directly
git clone https://github.com/LeckyHuang/test-architect ~/.claude/skills/test-architect
```

## Usage

Trigger by mentioning any of:
`生成测试` · `帮我测一下` · `测一遍` · `回归测试` · `迭代后测试` · `test-architect` · `测试报告` · `API测试` · `验收测试`

Or invoke directly: `/test-architect`

## Model configuration

Default: executor = current session model (Sonnet), reviewer = `advisor` tool (Opus).

Override per-project by creating `_qa/.qa-config.yml`:

```yaml
executor_model: claude-sonnet-4-6
reviewer_model: claude-opus-4-8
review_mode: selective   # selective | full | skip
```

## Iron rules

1. **Read-only**: never modifies business files (routes, models, config, `.env`)
2. **Evidence-anchored**: every conclusion must have machine-produced proof
3. **No cloud push**: test artifacts stay in `_qa/`, added to `.gitignore`
