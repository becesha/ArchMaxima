# 0005. Staged controls: the agent drafts its controls, Max installs them

Date: 2026-12-04. Status: accepted. Decided by: Max, in the project thread.

## Context

The hub enforces its most important rules by structure, not by sentences (principle 8 of v1, principle 3 "Structure over requests" of v2): denied commands in `.claude/settings.json`, the rule that keeps Max's wiki read only (then the `vault-guard` hook; since 2026-12-07 an `Edit` deny rule plus the sandbox, see `CLAUDE.md`), skills that fix how each flow runs. While building step 2, the remote file tools refused to write into `.claude/`, and Max applied the files himself with one command [measurement: `device_commit_files` rejected `.claude/settings.json`, 2026-12-04]. Max asked whether this is a general protection or something of ours, and asked to make it an explicit, named rule of the project [Max].

The reason behind the protection is general: a rule the constrained agent can rewrite is only a request. If the architect could edit its own permissions or remove its own hook, the guarantees of that principle would hold only as long as the agent chose to keep them *(interpretation)*.

## Decision

- The architect never writes into `.claude/`: settings, permissions, hooks, skills, agents.
- Every change to `.claude/` is staged in `data/_setup/claude/` with the same tree, as the full new version of each file.
- Before Max applies it, the architect gives a short Russian summary (what changes, why, what it means for Max) and the output of `diff -r .claude data/_setup/claude`.
- Max applies it on the host: `cp -r data/_setup/claude/. .claude/`.
- The architect then checks that the same diff is empty and commits the tracked files of `.claude/`.
- The same pattern goes into every architecture: its template names a staging folder and an install command for the owner.

## Consequences

- No change to permissions, hooks or skills happens without a human action, so the guarantees stay guarantees.
- One extra step per change. It is visible and short: a summary, a diff, one command.
- `data/_setup/` is private, so staged files are not in git until Max installs them and they are committed from `.claude/`.
- `settings.local.json` (personal paths) is staged the same way and stays ignored by git.

## Rejected

- Letting the agent edit `.claude/` and asking Max to review afterwards: review after the fact does not stop a hook from being switched off in between.
- Keeping the rule as a sentence only: the remote tools already block the write, but the rule should hold in any environment, so it is written down with its reason and backed by the staging folder.
