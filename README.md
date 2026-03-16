# Claude Code Execute Skill

An autonomous execution skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Give Claude a goal, and it will autonomously plan, implement, self-review, test, commit, and report -- without interrupting you for questions.

## What It Does

The Execute skill turns Claude Code into a fully autonomous coding agent. Instead of the usual back-and-forth, you describe what you want and Claude handles the entire workflow:

1. **Plan** -- Analyzes the goal, researches the codebase, creates a concrete task plan
2. **Implement** -- Executes tasks sequentially, running tests along the way
3. **Self-Review (x3)** -- Three rounds of gap analysis comparing plan vs. implementation
4. **Acceptance Test** -- End-to-end validation with real data, not mocks
5. **Git Commit** -- Clean commit with proper message
6. **Code Review** -- Independent review of all changes
7. **Final Report** -- Structured summary of everything done

## Installation

### Quick Install

```bash
# Create the skill directory
mkdir -p ~/.claude/skills/execute

# Download the skill file
curl -sL https://raw.githubusercontent.com/ysrock/claude-execute-skill/main/SKILL.md \
  -o ~/.claude/skills/execute/SKILL.md
```

### Manual Install

1. Create the directory `~/.claude/skills/execute/`
2. Copy `SKILL.md` into that directory
3. Restart Claude Code

## Usage

### Trigger with `/execute`

```
/execute Implement a REST API for user management with CRUD endpoints
```

### Or just describe what you want

The skill also triggers when you paste a long requirement description or say things like:
- "Implement this plan"
- "Build X"
- "Do Y"

## How It Works

### Phase 1: Plan

Claude reads your goal, quickly researches the relevant code, and writes a concrete plan to `tasks/todo.md`. Each task specifies exactly which files will be changed and what the change is. No confirmation needed -- it starts immediately.

### Phase 2: Implement

Tasks are executed in order. After each task, Claude marks it complete and runs relevant tests. If it hits a blocker, it makes an autonomous decision (choosing the simpler approach) and logs the assumption.

### Phase 3: Self-Review (3 rounds)

This is where Execute differs from typical AI coding. After implementation, Claude performs **three independent review rounds**, each time:

- Re-reading the original goal and checking every requirement
- Comparing the plan against actual implementation
- Verifying integration completeness (imports, registrations, interfaces)
- Running the full test suite

The mindset: *assume only 70% is done, and verify with skepticism.*

### Phase 4: Acceptance Test

Unit tests passing doesn't mean the feature works. Claude designs a real end-to-end scenario based on your original goal and runs it with real data. If it fails, it fixes and re-runs until it passes.

### Phase 5: Git Commit

Clean, well-messaged commit. Only specific files are staged (no `git add .`). Sensitive files are excluded.

### Phase 6: Code Review

An independent review pass checking correctness, consistency, simplicity, security, edge cases, and test coverage. Issues found are fixed immediately.

### Phase 7: Final Report

A structured report covering:
- Completion status
- Files changed
- Test results
- Acceptance test outcome
- Key decisions and assumptions
- Any remaining issues

## Key Principles

1. **Never stops to ask** -- fully autonomous, makes its own decisions on ambiguity
2. **Does more rather than less** -- every stated requirement gets implemented
3. **Self-review is real** -- re-reads actual code each round, not working from memory
4. **Tests are hard constraints** -- won't commit if tests fail
5. **Honest reporting** -- reports what's incomplete and what assumptions were made

## Customization

The skill is a single Markdown file. You can customize it by editing `SKILL.md`:

- Adjust the test command (default: `pytest`)
- Change the number of self-review rounds
- Modify the commit message format
- Add project-specific acceptance test patterns

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed and configured
- A project with a working test setup (recommended but not required)

## License

MIT
