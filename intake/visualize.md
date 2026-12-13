# Visualize: idea, later: take the design (tested model, predict-then-try, fresh reviewers), not the install

Date: 2026-12-10. Link: https://github.com/Aaryan1524/Visualize. Found by: Max (a post shared 2026-12-10). Status: open.
Inputs read: GitHub REST API (repo, tree, open issues, last commits), `SKILL.md`, `README.md`, `package.json`, all on 2026-12-10. Nothing was installed or run.

## What it is

An Agent Skill for Claude Code, Codex and Antigravity: a one-line request ("explain how X works") becomes one offline HTML page with a step-through 3D or 2D animation, voiceover, parameter sliders and a "Now You Try" challenge. Two engines: A for physical objects (Three.js), C for concepts (algorithms, data structures, protocols, circuits and logic).

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | Medium, for learning harnesses: its pipeline is a teaching pattern. One pure `simModel()` drives the animation, the numbers and the check of the learner's answer; a fresh-context verifier reviews the page; the reader predicts before seeing. For C++ and embedded topics (memory layout, ring buffer, interrupts, DMA) Engine C fits | `SKILL.md`, steps 2 to 5 [doc: github.com/Aaryan1524/Visualize, 2026-12-10] |
| Overlap with what the hub has | Partial: fresh-reviewer principle (`docs/principles.md`); the Claude app already renders inline widgets without any install | hub principles; app tools |
| Conflict with hub rules | Install goes into `~/.claude/skills/` by `git clone` plus `npm install` (global, outside the hub, rule 5 and rule 7); the review step dispatches two subagents, while our architectures have no subagents by default; a `publish` command opens PRs from Max's GitHub account (only on request) | `README.md` Install; `SKILL.md` step 4 and Publish |
| Maturity: age, pace, open issues | Created 2026-11-11, last push 2026-12-07, 19 open issues (two about the fix loop having no exit after round 2: #44, #49), version 3.2.0 after three majors in one month; 1519 stars (not evidence) | [measurement: GitHub API, 2026-12-10] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | `npm install` of ten dev dependencies incl. `puppeteer-core`, `kokoro-js`, TypeScript 7; Kokoro TTS model (~90 MB) downloads on first narration; needs Node 24+ and Chrome; writes `dist/` and `shots/`; heavy run per page (author: "not an instant one-shot") | `package.json`; `README.md` requirements |

## Verdict

`idea`, later. The design is worth taking into the C++ learning module; installing the whole studio is too heavy and too young (three majors in a month) for a first version. Sign to revisit: Max wants a polished visual for one topic and the module's own explainers are not enough; then a Level 2 trial in quarantine.

## What to take

- Single source of truth: the explainer and the self-check read the same tested model, so the numbers in a lesson cannot drift. For C++: the "model" is a small compiled program and its real output.
- Predict, then try: the learner answers before the reveal; the answer is checked by the model, not by the tutor's opinion.
- Fresh-context review of a lesson artifact, with blockers and nits and a round limit (and the lesson from #44: give the loop an exit).
- One standalone offline HTML file per explanation, kept next to the lesson notes.

## Max

