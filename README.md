# SDLC Orchestrator Skill

Runs the full development workflow end-to-end — from a problem statement (or optional JIRA
ticket) to a merged pull request — using model-optimised agents at each phase.

> Extracted from internal work at Bloomreach and published with permission; history squashed for confidentiality.

Why it exists and how it worked in practice: [Best practices nobody reads, or a workflow that runs them](https://michaelmetternich.com/articles/a-workflow-that-runs-best-practices/). Why the verify phase was added: [When nobody verifies anything](https://michaelmetternich.com/articles/when-nobody-verifies-anything/).

## Invoke

```
/sdlc PROJ-123
/sdlc fix the cache invalidation bug in the metrics pipeline
/sdlc
```

Accepts a JIRA ticket key, a free-text problem description, or nothing (prompts
interactively).

## What you get

| Phase | What happens |
|-------|-------------|
| **0 Bootstrap** | Reads CLAUDE.md, detects language / build command / test presence, writes `conductor/tech-stack.md` |
| **1 JIRA** *(optional)* | If JIRA is configured: links to an existing ticket, creates a new one, or looks up a key you provide. Skipped entirely when JIRA is not configured. |
| **2 Brainstorm** | Explores the codebase, proposes 2–3 approaches with trade-offs, agrees direction with you |
| **2b Verify the problem** | Before any approach: finds the original report (not a generated summary), asks you to restate the problem in your own words, and for bugs reproduces it, preferably as a failing test. Not reproduced means stop and decide; skipping is allowed but shows up in the PR |
| **3 Planning** | Opus subagent writes a detailed plan to `.claude/plans/` covering approach, tests, and PR description |
| **4 Implementation** | Sonnet subagent implements the plan (writes failing tests first when a test suite exists), runs the build — up to 3 fix-and-retry cycles |
| **5 Security Review** | Conditional: spawns a security agent if the diff touches HTTP calls, secrets, shell construction, or untrusted data parsing |
| **6 Quality Gate** | Runs `/simplify` then `/review`, applies fixes, confirms build is still green |
| **7 Commit & PR** | You approve the diff, then the skill commits, opens the PR via `gh`, and monitors CI + review threads |

## Why the verify phase

AI makes it cheap to pass a problem along: a bot summarises the support case, another writes the
ticket, another guesses the root cause, an agent implements it, a bot reviews it. Each step can
add assumptions, and nobody has to check the result against what the reporter actually said.
Phase 2b puts the check back at the start: the original words, a human who has read and restated
them, and a reproduction. A fix that never reproduced the problem cannot show that it fixed it.

## Two run modes

After the plan is presented you choose how to proceed:

- **Autonomous** — a single subagent runs Phases 4–6 unattended and reports back. You
  approve the diff once before anything is committed.
- **Step-by-step** — each phase runs with a checkpoint, giving you full visibility and
  control at every stage.

## Platform support

**GitHub.** Phase 7 (push, PR creation, CI monitoring, and review-thread resolution) uses
the GitHub CLI (`gh`). The repo must have a GitHub remote and you must be authenticated
(`gh auth login`).

## Prerequisites

| Requirement | Details |
|-------------|---------|
| `CLAUDE.md` in the project root | Strongly recommended. Run `/init` to generate one if missing. |
| GitHub CLI (`gh`), authenticated | Required for push, PR creation, and CI monitoring in Phase 7. Authenticate with `gh auth login`. |
| JIRA integration *(optional)* | Requires an Atlassian MCP server configured in your Claude Code setup, plus `JIRA_CLOUD_ID` (Atlassian API URL containing the cloud UUID), `JIRA_PROJECT` (e.g. `PROJ`), and `JIRA_PARENT` (epic key) present in CLAUDE.md. Without all three, the JIRA phases are skipped and the workflow runs without any issue-tracker coupling. |

## Skills and commands used

Phase 7 performs its own commit and `gh` PR operations inline — no external commit/PR
skill is required. The following generic Claude Code skills/commands are used when
available and skipped gracefully if not:

- `/security-review` — security analysis of the diff (Phase 5)
- `/simplify` and `/review` — code quality passes (Phase 6)
- `/init` — generates CLAUDE.md if the project lacks one

## Install

Copy this directory into your Claude Code skills folder:

```bash
cp -R sdlc-skill ~/.claude/skills/sdlc
```

Then invoke it with `/sdlc` in any project.

## Contributing

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Every change to a phase
file is reviewed for what it makes the agent do. Report security problems privately, as
described in [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).
