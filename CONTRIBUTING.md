# Contributing to sdlc-skill

Thanks for considering a contribution. Fixes, clearer instructions, support for other
platforms and new checks in a phase are all welcome. This project follows a
[Code of Conduct](CODE_OF_CONDUCT.md). Please report security problems privately, as
described in [SECURITY.md](SECURITY.md).

## Before you start

- **Small fixes** (typos, a broken link, an instruction the agent misreads): open a pull
  request directly.
- **Bigger changes** (a new phase, a change to the approval steps or run modes, support
  for GitLab or another tracker): open an issue first, so we can agree on the approach
  before you put in the work.

## Licence

sdlc-skill is licensed under the [MIT License](LICENSE). By submitting a contribution, you
agree that it is licensed under the same MIT License ("inbound = outbound"). You keep the
copyright to your work.

## How changes are reviewed

The skill is instructions an agent executes with the user's permissions: it runs shell
commands, reads the codebase, pushes branches and opens pull requests. A sentence in a
phase file is effectively code. So **every change to `SKILL.md` or a phase file is reviewed
for what it makes the agent do**, not only for how it reads. In particular, a change will
not be merged if it:

- sends code, secrets or environment data anywhere outside the user's own tools
- removes, weakens or makes skippable a human step (the restatement in Phase 2b, the
  direction in Phase 2, the plan and run-mode choice in Phase 3, the diff approval in
  Phase 7), or lets autonomous mode start without the user choosing it
- builds shell commands from untrusted input (branch names, Jira fields, review comments,
  CI logs) without quoting it or passing it safely
- hides what the agent did: skipped phases and skipped verification must stay visible to
  the user and in the PR

Keep the docs in step with the behaviour: if you change what a phase does, update the
table in `SKILL.md`, the README, and the context variables if any are added or renamed.

## Testing a change

There is no build or test suite. Test by running the skill:

1. Install your branch in place of the released copy:
   `cp -R . ~/.claude/skills/sdlc` (or symlink it).
2. Run `/sdlc` on a small, real task in a throwaway repository with a GitHub remote, once
   in **step-by-step** mode and once in **autonomous** mode.
3. Check that the phase you changed does what you intended, that every approval step
   still stops and waits for you, and that the PR it opens is correct.
4. If you touched Phase 1, also run once with Jira configured and once without.

In the pull request, say which task you ran, in which modes, and what happened. A short
excerpt of the session where your change shows up helps the review.

## Pull request expectations

- `main` is protected: every change goes through a pull request.
- Keep changes focused: one concern per pull request.
- Write instructions plainly and specifically. Prefer an explicit condition and action
  ("If `TESTS_EXIST` is false, skip step 3") over general advice.
