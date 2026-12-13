# Conductor kit: platform facts

Kit v1, 2026-12-07, for project instructions v3. Source: hub `prompts/conductor-kit/conductor-platform.md`. Read before any claim about what the platform does. Each fact carries its source and check date; recheck after a major Claude update (hub `docs/process.md`, "Auditing the hub itself").

| Fact | Consequence for the hub | Source |
|---|---|---|
| Project instructions (up to 16,000 characters) reach the main chat and every new thread, local ones included; changes reach new threads only | the instructions hold only what both the conductor and threads need, plus the conductor's role; procedures live here and in hub skills | [doc: code.claude.com/docs/en/claude-projects, 2026-12-07] |
| Local (Remote Control) threads use the Claude Code settings of Max's PC, including hooks and permission rules; they start without project memory | the brief carries what a thread needs from memory | [doc: claude-projects, 2026-12-07] |
| Cloud threads do not apply `.claude/settings.json` permission rules or hooks | all threads run on Max's PC (ADR 0006) | [doc: claude-projects, 2026-12-07] |
| Threads may start without asking; "Propose threads and wait for my go-ahead before starting them" makes the main chat ask | the phrase stays verbatim in the instructions | [doc: claude-projects, 2026-12-04] |
| Telling the main chat to proceed does not unblock a thread waiting on a permission prompt; it is answered in the thread | tell Max to answer in the thread | [doc: claude-projects, 2026-12-07] |
| Local threads run in auto mode; `deny` rules hold in every mode, `ask` rules still prompt | a gate that must hold is an `ask` or `deny` rule in the hub's settings, not a request | [doc: claude-projects, 2026-12-05; best-practices, 2026-12-07] |
| Project files are read under `/mnt/project-files/`; uploads are copies | the kit is re-uploaded after every hub change to it | [doc: claude-projects, 2026-12-07] |
| The main chat has no folder access on Max's PC; it reads project files and has built-in subagents for web lookups | it reaches the hub only through threads | [Claude: conductor's self-report, 2026-12-04; the docs do not describe the main chat's tools; measured: reads the wiki index in project files, 2026-12-05] |
| Directories in `additionalDirectories` (or granted with `--add-dir`) become writable for sandboxed Bash | the wiki is never in `additionalDirectories`; `sandbox.filesystem.denyWrite` keeps it read only | [doc: code.claude.com/docs/en/sandboxing, 2026-12-07] |
| `CLAUDE.md`: target under 200 lines; it is context, not enforcement; `@` imports still load at start; `.claude/rules/` with `paths:` and skills load on demand | thread procedures go to skills and path rules | [doc: code.claude.com/docs/en/memory, skills, 2026-12-07] |
