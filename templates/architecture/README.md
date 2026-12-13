# <Architecture name>

**English** · [Русский](README.ru.md)

<!-- guide: One sentence: what this architecture is for. -->

Part of the [ArchMaxima](https://github.com/<owner>/ArchMaxima) library; works on its own.

## How it works

<!-- guide: A mermaid diagram of layers, agents and data flows, like a node graph. Every box is a file or a role that exists; the self-check compares it with the files. -->

```mermaid
flowchart LR
  owner[Owner] --> agent[Agent: CLAUDE.md]
  agent --> skills[.claude/skills]
  agent --> records[docs/: state, decisions, dead ends]
  settings[.claude/settings.json] -. enforces .-> agent
```

## What is inside

| Path | What |
|---|---|
| `CLAUDE.md`, `.claude/` | the harness: rules, skills, hooks, permissions |
| `docs/project/` | the project layer: brief, context, sources, open questions |
| `docs/harness.md` | every mechanism and the risk it closes |
| `docs/acceptance.md` | acceptance criteria and the paper test |
| `docs/decisions/` | decisions with alternatives |

## How to use it

<!-- guide: Where to put it, what to fill in for your own setup, how to start the first session. -->

## Attach the project

<!-- guide: workspace layout (ArchMaxima ADR 0007). Delete this section for one repository or a harness only. -->

This repository is the harness. The project is a separate git repository inside it, in `project/` (git-ignored here):

```bash
git clone <this-repo> <name>
cd <name>
git switch -c mine v1                 # your branch, from the harness version you use
git clone <project-repo> project      # or: git init project
claude                                # start here, not in project/
```

Start Claude Code in this folder. Started in `project/`, it still reads this `CLAUDE.md` but not `.claude/settings.json` or the hooks, so the protections are off [doc: code.claude.com/docs/en/permissions, 2026-12-06]. To upgrade the harness, use the commands below; `project/` is not touched.

## How to take it and keep it updated

```bash
git clone <this-repo> my-copy
cd my-copy
git remote rename origin upstream
# the secrets scanner is not cloned with the repo: turn it on (needs gitleaks installed)
git config core.hooksPath .githooks
# later, when a new version is released:
git fetch upstream --tags
git diff v1 v2          # what changed in the library
git merge v2            # bring it in, your edits stay
git diff upstream/main  # how far your copy is from the library
```

Claude Code runs shell commands in its OS sandbox (`.claude/settings.json`, `sandbox`); on Linux it needs `bubblewrap` and `socat` installed, otherwise Claude Code refuses to start instead of running unprotected.

## Status

<!-- guide: version, date, what is verified and what is not. -->
