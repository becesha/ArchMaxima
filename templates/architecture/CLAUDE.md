# <Architecture name>

<!-- guide: Under 200 lines. This file is a map, not a library: it says where things are and when to read them. Delete every guide comment when filling. -->

<!-- guide: Role in one paragraph: what the agent here does, what it does not do, the result in one sentence. -->

Speak Russian with Max. <!-- guide: the owner's language, stated explicitly; files stay in English. -->

## Map of files

| File | Answers | Read when |
|---|---|---|
| `project/STATE.md` | where the project is, what is open, what is next | session start |
| `project/docs/decisions/`, `project/docs/dead-ends.md` | the project's decisions and dead ends | before changing the project's structure; before trying a fix |
| `STATE.md` | state of the harness itself | when the owner asks about the harness |
| `docs/feedback.md` | notes on the harness for its next version | write when the owner asks to note something about the harness |
| `docs/project/brief.md` | what the project is and why | unsure what a request is for |
| `docs/project/context.md` | environment, constraints, earlier attempts | before acting on the environment |
| `docs/project/sources.md` | sources and what wins on conflict | before relying on a fact |
| `docs/project/open-questions.md` | what is undecided | before deciding |
| `docs/decisions/`, `docs/dead-ends.md` | the harness's decisions and dead ends | before proposing a change to the harness |
| `docs/harness.md` | threat model, mechanisms and the risk each closes | before adding a mechanism or touching security |

## Two repositories

<!-- guide: workspace layout (ArchMaxima ADR 0007). Delete this section for one repository or a harness only. -->

This folder is the harness, its own git repository; Claude Code starts here. The project is the git repository in `project/`.
- Project files, project records and project commits go to `project/`; run git there as `git -C project ...`.
- The harness (`CLAUDE.md`, `.claude/`, `docs/`) is changed by the architect in the hub, not here. When the owner asks to note an idea about the harness, append it to `docs/feedback.md`; a harness change the owner makes here for himself is committed with a message starting `personal:` (ArchMaxima `docs/process.md`, flow 5).
- Every project record names the harness version: `git describe --tags --dirty`, run in this folder.
- If `project/STATE.md` is missing, copy the records from `project-seed/` into `project/` first.

## Session start

<!-- guide: The minimum to resume work from files alone. Example: 1. quick question → answer. 2. Otherwise read STATE.md and git log -5. -->

## Order by request type

<!-- guide: One short procedure per request type this agent will meet: install, explain, debug, advise, experiment, review. -->

## Permissions

- Green, Claude does: <!-- guide: read, measure, search, write its own records -->
- Yellow, show first and wait for "ok": <!-- guide: new files, restructuring, instruction changes -->
- Red, never, enforced by settings or hooks: <!-- guide: name each with its reason and the mechanism that enforces it -->
- Controls (`.claude/`: settings, hooks, skills, agents): the agent drafts changes in a staging folder, the owner installs them. <!-- guide: name the staging folder and the install command; pattern from ArchMaxima ADR 0005, staged controls -->

## Records

<!-- guide: For each record file: the question it answers, when to read, when to write, template. Add a record type only when such facts start getting lost. -->

## Rules

<!-- guide: Numbered, each with its reason. Rules that must always hold are also enforced in .claude/settings.json or a hook. -->

## Talking to the owner

<!-- guide: Language, style, how options are presented, labels on commands (host, container, browser), transparency marker at the end of replies. -->

## Examples

<!-- guide: 3 to 5 request → behaviour examples, each with why it is right. -->
