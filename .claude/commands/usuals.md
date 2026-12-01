# The Usuals — Two-Round Review

Run the standard 6-agent review pipeline against the latest changes, then feed all findings back to each agent so they can react to the full picture.

## How the agents are launched

The personas are prompt files in `.claude/` (`.claude/<name>.md`), not registered agent types, so there is no agent called `code-reviewer` to select. Start a general-purpose agent for each one and have it read its own persona file as its first step; do not paste the file into the prompt.

- **Model:** the runner's standing rule for review agents, when they have one (for example "all reviews on the top model"). Only when there is no such rule, the `model:` in the persona's frontmatter.
- **Read-only:** every reviewer in Rounds 1 and 2 is told not to edit, create or delete files, not to run git or artisan commands that write, and not to run the test suite. The one write allowed is its own report file.
- **Files, not pasted text:** save the Branch Context Brief and the diff to files in the session's scratch folder and give the agents the paths. Each agent writes its report to a file there and returns the same text.

If a persona file is missing, say which one and stop. Never run the review with a persona silently left out.

## Instructions

**Step 1 — Write the Branch Context Brief**

Write the brief yourself; do not hand this step to an agent. A subagent starts with none of this conversation, and the conversation is where the intent, the abandoned approaches and the known concerns are. `.claude/branch-context-analyst-v2.md` holds the method and the exact output format: follow it.
- Read the branch name, commit log, and file change summary
- Go through the full conversation history (what the user asked for, problems encountered, approaches tried and abandoned, trade-offs made, known concerns)
- Produce a structured **Branch Context Brief** and save it to a file for the reviewers

If the conversation is short or thin (e.g., user just said "run the usuals" with no prior discussion), say what you could not infer and ask the user to fill in the gaps before proceeding.

**Step 2 — Get the diff**

Run `git diff HEAD~1 HEAD` for the last commit. For a full branch, fetch main first, as two separate commands: `git fetch origin main`, then `git diff FETCH_HEAD...HEAD`. Never diff against the local `main` branch: it is often behind.

**Step 3 — Round 1: Launch all 6 agents in parallel**

Launch these 6 agents simultaneously. Each agent receives:
- The path to its persona file, to read first
- The path to the **Branch Context Brief** from Step 1
- The path to the **diff** from Step 2, and the folder where the code is checked out

Agents:

1. **code-reviewer** — Code quality, correctness, best practices, potential bugs
2. **laravel-specialist** — Laravel/Eloquent conventions, service container usage, middleware patterns, Livewire idioms
3. **performance-engineer** — Query performance, N+1 risks, caching opportunities, scalability bottlenecks
4. **code-quality-pragmatist** — Over-engineering, unnecessary abstraction, dead code, YAGNI violations
5. **penetration-tester** — Security vulnerabilities: injection, IDOR, auth bypass, unvalidated input, exposed secrets
6. **chaos-engineer** — Resilience and failure modes: what breaks under load, missing error handling, race conditions, data consistency

Each agent should return findings as: **[SEVERITY: HIGH/MED/LOW]** — description, with the concrete failure — file:line

Each agent checks a finding against the code before reporting it, and does not flag a decision listed in the brief unless it can show a concrete defect.

**Step 4 — Round 2: Cross-feed all findings back to all 6 agents in parallel**

Combine all Round 1 reports into one file. Then continue the same 6 agents, all at once, by sending each a follow-up message (SendMessage in Claude Code) with the path to the combined file. Do not start new agents: these six have already read the brief, the diff and the code, so none of that is sent again.

Only when an agent can no longer be continued, start a fresh one for that persona with the brief, the diff and the combined findings.

Each agent should respond from their own perspective:
- **Agree or disagree** with findings raised by the other agents — explain why
- **Escalate or downgrade** any finding where their domain expertise gives them a stronger view
- **Flag anything missed** that the other agents' findings make more visible in hindsight
- **Call out contradictions** between agents and state which view is correct from their lens

Each agent returns a short Round 2 report: only new information, escalations, disagreements, or corrections — not a repeat of their Round 1 findings.

**Step 5 — Produce the final consolidated list**

After all Round 2 reports are back, compile the final output. Every item keeps the `file:line` its reviewer gave and says how many agents raised or confirmed it:

```
## CONSENSUS (flagged or confirmed by 2+ agents)
[HIGH] ...

## ESCALATED IN ROUND 2
[HIGH] (was MED/LOW in Round 1) ...

## SINGLE-AGENT (credible, no contradiction)
[MED] ...
[LOW] ...

## CONTRADICTIONS
- Agent A said X, Agent B disagreed — verdict: ...

## DISMISSED
- Finding X: majority of agents pushed back — reason: ...
```

**Step 6 — Report back**
Present the final consolidated list to the user. Ask: "Want me to implement all of these, or just the HIGH items?"

Fix only files in the branch's diff. Findings in sensitive code (payments, refunds, payouts, pricing, auth, or any path your project lists as needing human sign-off) go in their own list, "sensitive code: for a person to decide", and are not implemented unless the user names the finding and says to.

**Step 7 — Post-fix verification (after fixes are applied)**

Once the user approves and review fixes have been implemented, launch the **post-fix-verifier-v2** agent (a new agent, started the same way as the reviewers; it runs tests, so the read-only rule above does not apply to it). This agent receives:
- The **Branch Context Brief** from Step 1
- A summary of the **review fixes that were just applied**

The verifier will:
1. Run a safety pre-flight check (confirm test DB config is correct)
2. Run branch-scoped tests (tests related to changed files)
3. Run the full suite only when the user asked for a full run; otherwise the scoped tests are the check, with every failure named as pre-existing (listed in the project's known-failures file, e.g. `tests/known-failures.txt`) or new
4. Validate that the branch still achieves its original intent (the most important check — review fixes sometimes accidentally undo the very change the branch was built for)
5. Flag coverage gaps for changed files without tests

If the verifier returns **FAIL**, do not commit. Report the failures and ask the user how to proceed.
If it returns **PASS** or **PASS WITH WARNINGS**, present the report and ask: "Ready to commit?"
