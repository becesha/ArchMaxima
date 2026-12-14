# The five CCA-F domains as a harness checklist

Checked against documentation: 2026-12-04. Sources: the structure (five domains and their tasks) is that of the official exam guide of the Claude Certified Architect, Foundations exam (Anthropic); the titles here are retold from Max's study notes on it (before 2026-10), not copied from the guide; the questions are Max's own, and no exam questions are included [Max]; current Claude Code documentation [doc]; ArguMaxima's comparison of the notes with the documentation, 2026-12-04 [Max]. The approaches in the notes hold; product syntax in them is partly outdated (table at the end).

Use: at stage 1 and stage 3 of a new architecture, go through the questions. A question with no answer in the design is either an open question or a deliberate "not needed yet", written down.

## Domain 1. Agentic architecture and orchestration

| Task | Question for the harness |
|---|---|
| D1.1 Agentic loops | Where does the agent's loop stop, and on what signal? |
| D1.2 Coordinator and subagents | Does any work need a separate agent, or is one chat enough? |
| D1.3 Subagent invocation and context passing | What exactly does a subagent receive, given it inherits no conversation? |
| D1.4 Multi-step workflows with enforcement and handoff | Which steps are mandatory, and what enforces them besides a sentence? |
| D1.5 Hooks for interception and normalization | Which "always" or "never" belongs in a hook? |
| D1.6 Task decomposition | Which work is a fixed chain of steps, which is open and adaptive? |
| D1.7 Session state, resumption, forking | What file lets a new chat continue? When does a stage end with a checkpoint and a fresh chat? |

## Domain 2. Tools and MCP

| Task | Question for the harness |
|---|---|
| D2.1 Tool interfaces with clear descriptions | Are skill and tool descriptions specific enough to trigger right and not collide? |
| D2.2 Structured errors | Does every tool or script fail with a category, and is "nothing found" an answer, not an error? |
| D2.3 Distribute tools across agents | Does each role see the minimum set of tools it needs? |
| D2.4 MCP servers in Claude Code | Which MCP servers, at which scope, with which tools allowed, asked, denied? |
| D2.5 Built-in tools | Grep before reading? Edit over rewrite? |

## Domain 3. Claude Code configuration

| Task | Question for the harness |
|---|---|
| D3.1 CLAUDE.md hierarchy and scope | What is always loaded, at which level, and is it under 200 lines? |
| D3.2 Commands and skills | Which rare or multi-step procedures become skills, and which run in a forked context? |
| D3.3 Path-specific rules | Which conventions load only for certain files? |
| D3.4 Plan mode or direct execution | When must the agent plan and wait? |
| D3.5 Iterative refinement | Are criteria given as a complete list with input and output examples? |
| D3.6 CI/CD | What runs without a human, with which flags and permissions? |

## Domain 4. Prompts and structured output

| Task | Question for the harness |
|---|---|
| D4.1 Explicit criteria | Are judgments driven by explicit categories, not "be careful"? |
| D4.2 Few-shot | Are there examples with the reason they are right? |
| D4.3 Structured output with schemas | Where a format matters, is there a schema, and a separate check of meaning? |
| D4.4 Validation, retry, feedback | When does a retry help, and when is the information simply missing? |
| D4.5 Batch processing | Is any work batchable, and how are failures in a batch handled? |
| D4.6 Multi-instance and multi-pass review | Is the important result checked by a fresh context that sees only the result and criteria? |

## Domain 5. Context and reliability

| Task | Question for the harness |
|---|---|
| D5.1 Long conversations | Are the key facts on top? What happens when the chat gets long? |
| D5.2 Escalation and ambiguity | On which explicit criteria does the agent stop and ask? |
| D5.3 Error propagation | Does an error carry enough context for the next step to recover? |
| D5.4 Context in large codebases | Are external files the memory, read by grep then targeted reading? |
| D5.5 Human review and confidence | Are metrics broken down by segment, so an aggregate does not hide a failing part? |
| D5.6 Provenance and uncertainty | Does every claim keep its source and date through the pipeline; are conflicts marked, not resolved silently? |

## What changed since the notes

| In the notes | Now, with check date |
|---|---|
| `@import file` in CLAUDE.md | `@path/to/file`, up to 4 hops, expanded at once, so it does not save context ([memory](https://code.claude.com/docs/en/memory), 2026-12-04) |
| `/project:` and `/user:` commands | commands merged into skills: `.claude/skills/<name>/SKILL.md`; `.claude/commands/` still works ([skills](https://code.claude.com/docs/en/skills), 2026-12-04) |
| Subagents launched with the `Task` tool | the tool is `Agent`; definitions in `.claude/agents/*.md` ([sub-agents](https://code.claude.com/docs/en/sub-agents), 2026-12-04) |
| Subagents inherit no context | no conversation history, but a regular subagent loads the CLAUDE.md hierarchy; Explore and Plan skip it; `omitClaudeMd: true` turns it off ([sub-agents](https://code.claude.com/docs/en/sub-agents), 2026-12-04) |
| Hooks: PreToolUse and PostToolUse | more than 30 events, among them `SessionStart`, `UserPromptSubmit`, `PreCompact`, `SubagentStop`; deny with `permissionDecision: deny` or exit code 2 ([hooks](https://code.claude.com/docs/en/hooks), 2026-12-04) |
| Project settings | `settings.json` is read from the start folder, `settings.local.json` from the git root; settings do not inherit from parent folders ([settings](https://code.claude.com/docs/en/settings), 2026-12-04) |
| No size for CLAUDE.md | aim for under 200 lines per file ([memory](https://code.claude.com/docs/en/memory), 2026-12-04) |
| Skill frontmatter: name, description | also `when_to_use`, `argument-hint`, `context: fork`, `agent`, `background`, `allowed-tools`, `disallowed-tools`, `paths`, `hooks`, `disable-model-invocation`, `user-invocable`; description plus `when_to_use` cut at 1,536 characters in the listing; body under about 500 lines ([skills](https://code.claude.com/docs/en/skills), 2026-12-04) |

## Beyond Foundations

A Claude Certified Architect, Professional exam is described by third-party sites with seven domains, guide version 1.0 effective July 2026: solution design and architecture; models, prompting and context engineering; integration; evaluation, testing and optimization; governance, safety and risk; stakeholder communication and lifecycle; developer productivity ([educative](https://www.educative.io/courses/claude-certified-architect-professional-exam/what-this-exam-tests), 2026-12-04) [community, unverified]. It covers what Foundations covers least: evaluation, risk and lifecycle. Wanted: the official exam guide.
