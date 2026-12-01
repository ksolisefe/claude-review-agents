# Claude Code Review Agents

A two-round, multi-agent code review pipeline for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Six specialist agents review your branch diff in parallel, then cross-examine each other's findings to surface consensus, contradictions, and blind spots.

## What's in the box

### Pipeline commands (`.claude/commands/`)

| Command | Description |
|---------|-------------|
| `usuals-v2` | Full pipeline: context gathering → 6-agent review → cross-examination → consolidated report → post-fix verification |
| `usuals` | Same pipeline using v1 agent definitions (more verbose prompts) |

### Agents (`.claude/`)

**Pipeline orchestration:**

| Agent | Role |
|-------|------|
| `branch-context-analyst-v2` | Pre-review: the method and output format the session follows to write the Branch Context Brief (intent, decisions, trade-offs) from the conversation + git data |
| `post-fix-verifier-v2` | Post-fix: runs the branch's own tests, labels each failure pre-existing or new, validates branch intent survived the fixes, flags coverage gaps |

**Review panel (6 agents, v1 + v2 variants):**

| Agent | Focus |
|-------|-------|
| `code-reviewer` | Correctness, readability, duplication, best practices |
| `laravel-specialist` | Eloquent patterns, queue/job design, Blade/Livewire, Laravel conventions |
| `performance-engineer` | Query performance, caching, memory, scalability |
| `code-quality-pragmatist` | Over-engineering, unnecessary abstraction, YAGNI violations |
| `penetration-tester` | OWASP Top 10, auth gaps, injection, data exposure |
| `chaos-engineer` | Failure modes, error handling gaps, race conditions, resilience |

**Utility agents:**

| Agent | Role |
|-------|------|
| `branch-scope-test-runner` | Maps changed files to tests and runs them |
| `php-pro` | PHP 8.x language-level review |

**Personality agents (fun, optional):**

| Agent | Vibe |
|-------|------|
| `Jenny` | Specification compliance auditor |
| `karen` | Project reality manager / status assessment |
| `vex` | Cyberpunk-flavored reviewer |

## How it works

The pipeline runs in 7 steps:

1. **Context gathering** — the session itself writes a Branch Context Brief, following `branch-context-analyst-v2`. It is not delegated: a subagent starts without the conversation, and the conversation is where the intent, abandoned approaches and known concerns live.
2. **Diff collection** — `git fetch origin main`, then `git diff FETCH_HEAD...HEAD`, so the review compares against today's main, never a stale local `main`
3. **Round 1** — All 6 reviewers launch in parallel, read-only, each reading its own persona file plus the brief and the diff (passed as file paths). Each verifies a finding against the code before reporting it, and leaves decisions recorded in the brief alone unless it can show a concrete defect.
4. **Round 2** — The same 6 agents are continued with everyone's combined Round 1 findings (not relaunched from scratch), reacting from their own lens: agree, disagree, escalate, dismiss
5. **Consolidation** — Findings grouped into: Consensus, Escalated, Single-Agent, Contradictions, Dismissed, each keeping its `file:line` and how many agents raised or confirmed it
6. **Report** — Presented to the user, who chooses what to fix. Only files in the branch's diff are changed, and findings in sensitive code (payments, pricing, auth, or anything your project marks for human sign-off) are listed for a person to decide, never fixed automatically.
7. **Verification** — After fixes, `post-fix-verifier-v2` runs the branch's own tests, names each failure pre-existing or new, and checks the branch still achieves its original intent. The full suite runs only when you ask for it.

### How the agents are launched

The personas are prompt files in `.claude/`, not registered agent types. The command starts a general-purpose agent for each one and has it read its own persona file first. The model comes from your own standing rule for review agents if you have one, otherwise from the persona's `model:` frontmatter. If a persona file is missing, the run stops and says which one, instead of silently reviewing with five.

## Installation

Copy the `.claude/` directory into your project root:

```bash
cp -r .claude/ /path/to/your/project/.claude/
```

Make sure `.claude/` is **not** in your `.gitignore` if you want these tracked in your repo.

## Usage

In Claude Code, run:

```
/usuals-v2
```

Or say "run the usuals" in conversation after doing some work on a branch.

## Customization

- **v2 agents** are concise and generic — designed for any Laravel project
- **v1 agents** are more verbose with detailed methodology sections
- Add project-specific notes to any agent by editing the relevant `.md` file
- The `post-fix-verifier-v2` safety rules should be reviewed for your project's test DB naming convention
- If your main branch carries known test failures, list them in `tests/known-failures.txt` (or similar) so the verifier reports them as pre-existing instead of failing the run

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- A git repository with a `main` branch
- For Laravel-specific agents: a Laravel project with Pest or PHPUnit

## License

MIT
