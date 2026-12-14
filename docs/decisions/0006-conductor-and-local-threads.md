# 0006. The conductor and local threads

Date: 2026-12-04. Status: accepted. Decided by: Max, in the interview for instruction v2 (`prompts/architect-instruction/interview-log.md`).

## Context

v1 of the architect was a single Claude Code agent in the hub folder. Max works with the hub through a Claude project in the desktop app: a main chat that coordinates and threads that do the work. He wants the main chat to be a conductor that plans, briefs and checks, with light work on a cheap model and real work in separate threads.

Two platform facts shape the setup [doc: code.claude.com/docs/en/claude-projects, 2026-12-04]: project instructions (up to 16,000 characters) go to the main chat and every new thread; cloud threads do not apply `.claude/settings.json` permission rules or hooks, while a thread on Max's computer through Remote Control does, but starts without project memory.

## Decision

- The project's main chat is the conductor. Its rules are the project instructions; their source with history is `prompts/architect-instruction/instruction-v3.md`. After Max's "да", the main chat applies changes to the settings.
- The hub's `CLAUDE.md` holds the rules for threads. The two layers do not repeat each other.
- Every thread runs on Max's PC through Remote Control, so the deny rules and the sandbox apply (the `vault-guard` hook named here first was replaced on 2026-12-07 by an `Edit` deny rule plus the sandbox, see `CLAUDE.md`). Its brief carries whatever it needs from project memory.
- Threads are proposed and start only after Max's go-ahead; the plan names them in advance.
- Light work (web search, raw data) goes to a Sonnet subagent; anything that needs understanding stays with the conductor or a thread.

## Consequences

- Work runs only while Max's PC is on and the desktop app or `claude remote-control` is running.
- The hub's structural guarantees hold in every thread.
- Two instruction files to keep consistent; the change list in `prompts/architect-instruction/` records why each rule exists.

## Rejected

- Cloud threads with folder access: convenient, but the hub's deny rules and hooks would not apply.
- One instruction file for everything: the conductor would carry thread rules it never executes.
