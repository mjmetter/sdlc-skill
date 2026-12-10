# Security policy

## Reporting a vulnerability

Please don't report security problems in a public issue. Use GitHub's private reporting
instead: on the repository's **Security** tab, choose **Report a vulnerability**
([direct link](https://github.com/mjmetter/sdlc-skill/security/advisories/new)). Only the
maintainer sees the report. If you can't use GitHub, email
[opensource@michaelmetternich.com](mailto:opensource@michaelmetternich.com) instead.

Include what you found, which phase file and instruction it concerns, how to reproduce it,
and what an attacker could do with it.

## What to expect

sdlc-skill is maintained by one person in their own time. You can expect a first reply
within two weeks, and a fix or a decision as soon after as the problem warrants. You'll be
credited in the advisory unless you'd rather not be.

## Supported versions

Only `main` gets security fixes.

## Scope

This project is a set of Markdown instructions that an AI agent follows, so a
vulnerability is an instruction that makes the agent do something unsafe. In scope:

- instructions that make the agent send code, secrets or environment data anywhere outside
  the user's own tools (for example to a URL, a third-party service or a public issue)
- instructions that bypass the human steps, such as the user's restatement of the problem
  in Phase 2b, the direction agreed in Phase 2, the plan and run-mode choice in Phase 3 or
  the diff approval in Phase 7, or that run in autonomous mode when the user chose
  step-by-step
- shell commands in the phases that are unsafe with untrusted input, such as branch names,
  ticket titles or descriptions from Jira, PR review comments or CI logs

Out of scope: what the underlying model or Claude Code does on its own, independent of
these instructions. Report those to Anthropic.
