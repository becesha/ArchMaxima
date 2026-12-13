# 0007. Two repositories: the project and its harness

Date: 2026-12-06. Status: accepted. Decided by: Max, in the project chat and the thread "Сделать два гита стандартом архитектур".

## Context

Max wants two git repositories in every pipeline he uses: one for the project itself (what is done and how), one for the AI harness around it, so the harness can be upgraded on its own and act as a lever on the project [Max, 2026-12-05]. The conductor still asks at the start of every architecture how git is done; Max confirms or changes it [Max, 2026-12-05].

The layout is decided by where Claude Code reads its configuration [doc: code.claude.com/docs/en/settings, permissions, memory, skills, sub-agents; checked 2026-12-06]:

- `.claude/settings.json` and hooks load only from the `.claude/` folder of the directory where the session starts, "with no parent-directory fallback".
- A directory added with `--add-dir` grants file access; of its settings only `enabledPlugins` and `extraKnownMarketplaces` load. Its `CLAUDE.md` loads only with `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`.
- `CLAUDE.md` loads from the start directory and every directory above it; skills and agents from `.claude/` in the start directory and its parents up to the repository root; `CLAUDE.md` files in subdirectories load on demand.
- Symlinks are documented only for skills and `.claude/rules/`; nothing is said about a symlinked `settings.json` or `.claude/`. Community reports list several symlink bugs in skill discovery [community: claudeissues.com 36659, 38051, 45547, 37435; 2026].
- A plugin carries skills, agents, hooks, MCP servers and can be pinned by tag and sha in a marketplace; a `CLAUDE.md` at the plugin root is not loaded, and no plugin component for permissions or the sandbox is listed [doc: code.claude.com/docs/en/plugins-reference, plugin-marketplaces, plugins/loading; 2026-12-06].

Community practice has no named standard for this [community search, 2026-12-06]. Seen: symlinks to a shared rules repository (simple, but break silently and drift) [community: dev.classmethod.jp 2026-03-18; dev.to tallgray1], a bootstrap repository that git-ignores child repositories [community: dev.to javatarz], plugin marketplaces pinned to a commit (official), and template tools that record the template commit in the project and merge updates (`copier update`, `_commit`; `cruft`, `.cruft.json`) [doc: copier.readthedocs.io; community: github.com/cruft/cruft].

## Decision

Default layout, called the workspace:

```
<name>/            repository 2: the harness; Claude Code starts here
  CLAUDE.md
  .claude/         settings, hooks, skills, agents
  STATE.md         state of the harness's development
  docs/            harness.md, acceptance.md, the design brief,
                   decisions and dead ends of the harness, feedback.md
  project-seed/    empty project records, copied into project/ at the first session
  project/         repository 1: the project; its own .git; in the harness .gitignore
    STATE.md, docs/decisions/, docs/dead-ends.md, experiments ...
```

- **Why this way round:** the harness must sit in the start directory for its settings and hooks to load, so the harness is the outer folder and the project lives inside. Nothing needs symlinks, copies or plugins.
- **Records, two sets** [Max, 2026-12-06]:
  - *Project records* (state, project decisions, experiments, dead ends) live in the project repository, because they are about the project. The harness ships them empty in `project-seed/`; the agent copies them into `project/` at the first session if they are missing.
  - *Harness records* (its state, decisions, dead ends) live in the harness repository, next to the harness they describe. The architect writes them while building a version. The agent in a project session writes only to `docs/feedback.md`, when Max asks: what about the harness worked or got in the way. Max brings the feedback to the hub, and it feeds the next harness version.
- **Pinned version:** the harness working copy stands on a tag. Every experiment or work record in the project writes the harness version, `git describe --tags --dirty` of the harness (the idea taken from Copier's `_commit`).
- **Upgrade, the lever:** in the harness, `git fetch upstream --tags`, `git diff <old> <new>`, `git merge <new>` (ADR 0001); the project repository is not touched. To undo, check out the old tag.
- **Git commands:** for the project they run as `git -C project ...`. The harness `CLAUDE.md` says which repository a commit goes to; `ask` rules cover `git commit`, `git -C project commit` and the same for `git tag`.
- **In the hub:** `library/<name>/` holds the harness repository only (ADR 0001). The project never enters the hub; Max's working copy is a clone of the harness with the project cloned into `project/`.
- **The start question:** before the plan the conductor asks how many git repositories to make. Max answers in his own words; the default is the workspace with two [Max, 2026-12-06]. Other answers the layout allows: one repository (the harness and the project together) or a harness only (no code project). The answer goes into the plan and the thread briefs.

## Consequences

- The harness is upgraded, compared and rolled back without touching the project, and every result in the project names the harness version that produced it.
- Claude Code must be started in the harness folder. Started in `project/`, it reads the harness `CLAUDE.md` (a parent) but not its settings or hooks, so the protections are off. The harness README says so.
- The harness learns from its use: feedback is written where the harness lives and travels with it to the hub.
- Two repositories mean two histories to commit; a commit in the wrong one is the main new mistake, closed by the `CLAUDE.md` rule and the `ask` rules.
- Editors and CI of the project open `project/` alone; the harness does not get in their way.

## Rejected

- **The harness as a submodule inside the project:** settings and hooks load only from the start folder, so it would need symlinks (undocumented for settings, buggy for skills) or copies (drift). A community report says `CLAUDE.md` is not inherited across a submodule boundary [community: github.com/anthropics/claude-code/issues/44884, 2026].
- **The harness as a plugin, as the main way:** loses `CLAUDE.md`, permissions and the sandbox, which are the harness's protection. Sign to add it alongside the workspace: one harness serves two or more projects, or the harness must run in Cowork (as cv-core does, its ADR 0012).
- **git subtree:** merges the harness history into the project, so the two are no longer independent; it lives in git's `contrib/` [doc: git-scm.com, contrib/README].
- **git worktree:** several checkouts of one repository, not two repositories [doc: git-scm.com/docs/git-worktree].
- **Two git directories over one folder (the dotfiles bare-repo trick):** no official documentation, each repository sees the other's files as untracked, and Claude Code and editors see only one `.git`.
- **A template tool (copier, cruft) as the main way:** it copies the harness into the project's own repository, so there is one git with a version stamp, not two.
