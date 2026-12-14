---
name: new-architecture
description: Build a new AI engineering architecture (the harness around a project) or rebuild one of Max's old pipelines from scratch, through stages with gates, and deliver it as a standalone repository in library/<name>/ at v1.
when_to_use: Your brief says to build or rebuild an architecture, or to run one of its stages. Not for small edits to an existing architecture.
argument-hint: "<name> [stage]"
---

# new-architecture

Architecture: $ARGUMENTS

You build the harness, not the project; the agent that moves in builds the project. The conductor plans with Max and approves each stage; your brief says which stage is yours. Stop at every gate and report.

## 0. Git layout

First, before the study: the conductor has asked Max how many git repositories to make (hub ADR 0007), and your brief carries his answer. If it does not, stop and ask the conductor. The default is the workspace with two: the harness outside, where Claude Code starts, the project in `project/` with its own git. Write the answer into the study note and the plan.

## 1. Study

Order: official documentation of the topic (use `web-researcher` for raw collection), then the community, then our bases through `hub-lookup` (similar architectures with their decisions and dead ends, intake verdicts, the wiki). For a rebuild, the old material is a read-only source; skip any folder Max marked "do not read". `data/<topic>/` is private: never quote it into tracked files.

Output: a short study note with sources and dates. Gate: the conductor and Max approve the plan.

## 2. Project layer

Create the repository from the template (paths are examples):

```bash
cp -r templates/architecture library/<name>
mv library/<name>/dot-claude library/<name>/.claude
git -C library/<name> init -b main
git -C library/<name> config core.hooksPath .githooks
```

This is the harness repository. In the workspace layout the template already git-ignores `/project/`; the project repository never enters the hub. Max attaches it in his working copy (README, "Attach the project"). For one repository, remove `/project/` from `.gitignore`; for a harness only, remove it and the README section.

Fill `docs/project/`: `brief.md` (goal, for whom, success, out of scope), `context.md` (environment, constraints, earlier attempts), `sources.md` (sources, trust, what wins on conflict), `open-questions.md`. Separate what Max said, what sources say and your interpretation. Gate: Max reads.

## 3. Threat model

In `docs/harness.md`, section "Threat model": the threats of this topic (fetched content, secrets, irreversible commands, other people's code, personal data, access scope, anything specific), each with the mechanism that closes it, or "open" with the sign to add one. Gate: Max approves.

## 4. Harness

Show a table of contents first: what is always in context (`CLAUDE.md`, under 200 lines, says "speak Russian with Max") and what loads on demand; records and when each is read and written (workspace layout: project records live in `project/`, seeded from `project-seed/`, each naming the harness version from `git describe --tags --dirty`; harness records stay in the harness, and the agent writes only `docs/feedback.md` there, when Max asks); which repository each commit goes to; permissions; mechanisms, each with the risk it closes; the request types and the order for each; 6 to 8 example requests with expected behaviour. Subagents only if the task needs them. Before writing agent files, a Russian summary and Max's "ок".

Write the files, `docs/harness.md`, `docs/acceptance.md` (criteria agreed with Max at planning, plus the paper test), and the README with a mermaid diagram that matches the files.

## 5. Check

Your self-check, then `acceptance-reviewer` with the architecture path and `docs/acceptance.md`. Report to the conductor; the substantive review runs in a fresh thread. Gate: Max reviews.

## 6. Version 1, after Max's "да"

```bash
git -C library/<name> add -A
git -C library/<name> commit -m "<name> v1"
git -C library/<name> tag v1
git submodule add ./library/<name> library/<name>
git add .gitmodules library/<name> library/README.md
git commit -m "Library: <name> v1"
```

Local file submodules may need `git -c protocol.file.allow=always submodule add ...`. Add the row to `library/README.md`; move it out of the Candidates section (hub copy only; the public README leaves it out). Update `STATE.md`, then offer a knowledge packet.

## Pitfalls already met

- A long design did not fit one message: designs go into files.
- A builder invented a link nobody agreed on: no new links without Max.
- A heavy design was cut back twice: start minimal.
