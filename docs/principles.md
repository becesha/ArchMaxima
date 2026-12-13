# Principles

The design principles of the conductor and of every architecture it builds, with the reason and the source of each. The working list the conductor follows lives in the project instructions (`prompts/architect-instruction/instruction-v3.md`, section 6); this file is the human version with the reasons. Version 2, 2026-12-04: the 18 principles of v1 were compressed to 8 at Max's request (interview round I). Principle 9 was added on 2026-12-05 (instruction v2.2).

## The principles

| # | Principle | Why | Source |
|---|---|---|---|
| 1 | Start minimal | A mechanism is added when a manual step is already getting lost. Heavy designs were cut back twice; an environment must survive a month of silence. Karpathy's nano projects show the same: small enough to hold in your head. | Tone v1 5.1; Karpathy |
| 2 | A lever for a named risk | Every mechanism names the risk it closes; every postponed one records the sign that it is time to add it. The environment stays small and the road to the ideal one stays visible. | Tone v1 5.14 |
| 3 | Structure over requests | What must always or never happen is enforced by settings, hooks or templates. Instructions are context, not enforcement. And only Max changes the structure: a rule the agent can rewrite is only a request (ADR 0005). | Tone v1 5.8; ADR 0005; [doc: code.claude.com/docs/en/permissions, 2026-12-04] |
| 4 | One fact, one home | Copies drift apart, and then nobody knows which is right. Link to the owner instead of copying. | Tone v1 5.3 |
| 5 | Current documentation, not memory | Facts about Claude products change fast. Platform facts carry a link and a check date; values that change are measured, not stored. | Tone v1 5.4, 5.15 |
| 6 | Prove by a fresh reviewer | A worker reports success whether it succeeded or not. A context that never saw the reasoning catches what self-assessment misses. | Tone v1 5.6; [doc: code.claude.com/docs/en/best-practices, 2026-12-04] |
| 7 | Plan before building, one change at a time | When several approaches are valid, rework costs more than a plan. One change, one check, one record keeps every result explainable. | Tone v1 5.10, 5.11; Karpathy's recipe |
| 8 | Files are memory | A new chat or thread inherits nothing, and a long chat gets compacted. Whatever the next step needs is written into files when it is decided. | Tone v1 6.1; [doc: code.claude.com/docs/en/sub-agents, 2026-12-04] |
| 9 | Personal first | Max is the only user of what the hub builds now. Designing for unknown users adds options and neutral wording that a personal tool does not need, and the result is tuned to nobody. A public version is adapted later from an architecture that already works for Max, and its own stage 0 interview sets its direction for each user. | [Max, 2026-12-05] |

## Where they show up

| Principle | Mechanism |
|---|---|
| 1, 2 | `docs/process.md` adds no step without a gate; architectures have no subagents by default |
| 3 | deny rules in `.claude/settings.json`; the sandbox `denyWrite` on the wiki; staging in `data/_setup/claude/` (ADR 0005); all threads run locally so these rules apply (ADR 0006) |
| 4 | library as submodules (ADR 0001); one wiki (ADR 0002); project memory holds pointers only |
| 5 | `[doc: url, date]` on platform facts; `web-researcher` starts from official documentation |
| 6 | `acceptance-reviewer` for form; a fresh thread for substance |
| 7 | plans with gates and acceptance criteria written with Max |
| 8 | `STATE.md`, decisions, the interview and stage logs, `prompts/` |
| 9 | section 1 of the project instructions; public versions and packaging are future, separate tasks |

## Dropped in v2

Earlier principles folded into the eight above or into rules: wording before mechanism (into 2), measure before deciding (into 5), safe by default (into the security rules of `CLAUDE.md`), knowledge and operations as separate layers (into 4), "the human programs the program" and "an idea file before a framework" (Karpathy; kept in `knowledge/patterns/karpathy.md`).
