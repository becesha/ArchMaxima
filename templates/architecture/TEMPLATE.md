# Template notes (delete this file when the architecture is created)

- The layout follows the official Claude Code project structure [doc: code.claude.com/docs/en/claude-directory, 2026-12-04]: `CLAUDE.md` at the root; `.claude/settings.json` (shared, in git); `.claude/settings.local.json` and `CLAUDE.local.md` (personal, git-ignored); skills in `.claude/skills/<name>/SKILL.md` and subagents in `.claude/agents/<name>.md`, added only when the task needs them.
- `dot-claude/` becomes `.claude/` when a new architecture is created (`new-architecture`, stage 2); remote file tools cannot write `.claude/` directly.
- Copy `GLOSSARY.md` from the hub root at creation, so the architecture stays standalone.
- Secrets scanner: `.gitleaks.toml` and `.githooks/pre-commit` (gitleaks, fails closed). After `git init`, run `git -C library/<name> config core.hooksPath .githooks`.
- Sandbox: `dot-claude/settings.json` turns on the Claude Code OS sandbox for Bash, with no unsandboxed fallback, and denies reads of home secrets [doc: code.claude.com/docs/en/sandboxing, 2026-12-04]. Widen it only with a named reason (a domain in `sandbox.network.allowedDomains`, a path in `sandbox.filesystem.allowWrite`).
- Mirrors are stamped and checked with the shell commands in the hub's `ru-mirror` skill.
- Git layout (ArchMaxima ADR 0007): by default the workspace, two repositories. This repository is the harness; `.gitignore` excludes `/project/`, where the project repository lives; `project-seed/` holds the empty project records. For one repository, remove `/project/` from `.gitignore`, move `project-seed/` content to the root and drop the "Two repositories" sections; for a harness only, delete `project-seed/` and those sections.
- Guide comments `<!-- guide: ... -->` are removed while filling.
