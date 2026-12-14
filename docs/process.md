# Process

Five flows run in this hub. Version 2, 2026-12-04 (instruction v2). Publishing to GitHub is not a flow here: it belongs to the publisher architecture (`library/publisher`, ADR 0010).

## Who works

| Role | Where | Does |
|---|---|---|
| Max | everywhere | describes tasks, decides at every gate, installs `.claude/` changes, runs quarantine trials |
| Conductor | the project's main chat | plans with Max, briefs threads, checks results, keeps the project's records current |
| Thread | Max's PC, through Remote Control (ADR 0006) | the real work in the hub, from a brief and `CLAUDE.md` |
| `web-researcher` | subagent in a thread, Sonnet | raw data from the web, GitHub, inbox items; no conclusions |
| `acceptance-reviewer` | subagent in a thread | form check of a finished architecture |

Every thread is proposed first and starts only after Max's go-ahead. A large stage ends with: "Этап закрыт", a proposed commit, and the question "new thread or stay here".

## 1. New architecture or rebuild

Started by Max: a short explanation of the task and "погнали профи". Steps: the `new-architecture` skill.

| Stage | Output | Gate |
|---|---|---|
| 1. Study and plan | the number of git repositories, asked first (two by default, ADR 0007); study note (official docs, then community, then our bases); plan with stages, the thread for each, acceptance criteria written with Max | Max approves the plan |
| 2. Project layer | `docs/project/` of the new architecture | Max reads |
| 3. Threat model | `docs/harness.md`, threat model: each threat with its mechanism | Max approves |
| 4. Harness | the agent's files, `docs/harness.md`, `docs/acceptance.md`, README with a mermaid diagram | Russian summary and Max's "ок" before agent files |
| 5. Check | `acceptance-reviewer` (form), a fresh thread (substance) | Max reviews |
| 6. Version 1 | own repository (the harness; the project stays in its own), tag `v1`, submodule in `library/`, row in `library/README.md` | Max's "да" to the commit |

A rebuild of an old pipeline is the same flow: the old files are a read-only source, the files are written from scratch, the README says what it was rebuilt from.

## 2. Inbox

Max drops anything into `inbox/` and says "добавил". A thread lists new items and extracts enough to classify them (`inbox-triage`); the conductor and Max decide where each goes: `knowledge/`, `intake/`, library candidates, `data/<topic>/`. After the decision the writes are done and logged in `inbox/.triage.log`. Nothing is deleted from `inbox/`.

## 3. Intake review

For someone else's tool, skill, paper or approach (`intake-review`). Read only, nothing installed or run; the trust levels and the quarantine live in the skill. Output: a public card in `intake/` with a verdict (`adopt`, `idea`, `reject`, `not-relevant`), a short explanation for Max, and a raw packet for the wiki whatever the verdict.

## 4. Knowledge packets for the wiki

Max's wiki is the one main wiki; the hub only reads it (ADR 0002). After a large stage or an intake review, a packet goes to `outbox/YYYY-MM-DD-<topic>/` in the wiki's format, in Russian, with Max's replies verbatim and the stage's commits (`knowledge-packet`). The thread ends with "Знания готовы: <paths>"; Max hands them to the wiki agent.

## 5. New version of an architecture

Started by Max in the hub: "новая версия архитектуры <name>" or "обнови обвязку <name>". Plain git does the work; no extra files (decided with Max 2026-12-06).

- **Two copies.** The reference is the harness repository in `library/<name>/`. Max's working copy is a clone of it in his project folder (for example `<WORK>/ArguMaxima/`), with the library as `upstream` (ADR 0001) and the project in `project/` (ADR 0007). It works on its own branch, started from a tag.
- **While working.** Notes about the harness go to `docs/harness-feedback.md` in the records of the session that saw the problem (in a two-git architecture, inside `project/`). A concrete change is a request folder `docs/harness-requests/HR-NNN-<slug>/` next to it, with the evidence, the full new text and a diff, scoped to one module or the whole harness; the session gives Max a ready line for the hub ("обнови обвязку <name>, модуль <id>: запрос HR-NNN в ..." or "... целиком: ..."). That line starts this flow. A change Max makes to his harness is an ordinary commit; a change meant to stay his own starts its message with `personal:`. Git history is the record of deviations.
- **The upgrade, in a local thread** (needs read access to the working copy, asked once):
  1. `git -C <working copy> status`: uncommitted changes are committed by Max first.
  2. `git -C library/<name> fetch <working copy> <branch>`, then `git log vN..FETCH_HEAD` and `git diff vN FETCH_HEAD`: what changed in the working copy since its tag. Read the `harness-feedback.md` files and the open `harness-requests/` there; a request's scope says whether the change touches one module or the whole harness.
  3. A table for Max: each commit and each feedback entry, marked "to the library", "stays personal" (`personal:` commits by default) or "drop", with a reason. Max decides.
  4. In `library/<name>/`: apply what goes to the library (`git cherry-pick`, or rewrite), update `docs/`, check as in flow 1, stage 5; commit and tag `vN+1` after Max's "да", then move the submodule pointer in the hub.
  5. For Max, host commands in the working copy: `git fetch upstream --tags`, `git merge vN+1`. Git keeps his `personal:` commits; a conflict means the library changed the same lines, and Max resolves it.
- **Why git and not a deviations file:** commits already say what changed, when and why; a second record would drift from them (principle 4).

## Auditing the hub itself

An audit of the hub, by a fresh thread, checks three things besides its checklists. Added 2026-12-05 after a miss (`prompts/architect-instruction/misses.md`):
1. Every platform claim in the project instructions and `CLAUDE.md` is checked line by line against the current docs, with the URL and the check date.
2. Every gate that must hold ("да" before a commit, Max-only files) is a `deny` or `ask` rule in settings, not a sentence; local threads run in auto mode.
3. The check is repeated after every major Claude update.
