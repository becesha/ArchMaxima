# Karpathy's patterns for agent work

Checked: 2026-12-04. Sources: the LLM Wiki gist, the autoresearch repository, Karpathy's GitHub profile [doc]; Max's wiki and ComfyUI lab, which already apply two of them [Max].

## LLM Wiki: compile knowledge once, keep it current

[Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) [doc]. Instead of re-deriving answers from raw documents on every question, the agent builds and maintains a persistent, interlinked markdown wiki between the human and the sources: "a persistent, compounding artifact".

- Three layers: immutable raw sources the agent only reads; the wiki the agent writes and the human reads; a schema file (`CLAUDE.md` or `AGENTS.md`) with structure, conventions and workflows that co-evolves with the human.
- Operations: ingest (one source can touch 10 to 15 pages; summary, related pages, index, log), query (answer with citations; valuable answers are filed back), lint (contradictions, stale claims, orphans, missing links, gaps).
- `index.md` is read first; `log.md` is append-only with parseable prefixes.
- It is an *idea file*: it communicates the pattern and leaves the specifics to the agent and the human. "The document's only job is to communicate the pattern. Your LLM can figure out the rest."

In the hub: Max's wiki is built on it (ADR 0002). The idea-file stance shapes the template: an architecture states the pattern and the rules, and the future agent fills in specifics with its owner *(interpretation)*.

## autoresearch: the human programs the program

[Repository](https://github.com/karpathy/autoresearch) [doc]. The agent improves a small model overnight.

- The human edits only `program.md`, the agent's instructions. The agent edits only `train.py`. `prepare.py` is fixed.
- Each run has a fixed 5-minute budget, so results are comparable whatever the agent changes.
- One metric (validation bits per byte); after each run the agent keeps or discards the change and repeats.
- Deliberately small: about three files that matter.

In the hub: a former principle (v1), "the human programs the program", now kept only on this page (`docs/principles.md`, "Dropped in v2"). When an architecture includes an improvement loop, it separates the human-owned instructions, the one thing the agent may change, the fixed budget and the single metric *(interpretation)*.

## A recipe for training neural networks

Blog post, 2019-04-25 [doc]. Build the end-to-end skeleton first, get a baseline, then change one thing at a time with a prediction written before the run; look at the data and every output; trust numbers from the source of truth, not memory.

In the hub: principle 7 (plan before building, one change at a time) and the ComfyUI lab method, adapted there from training to inference [Max].

## The nano projects: small and readable

`nanoGPT`, `nanochat`, `llm.c`, `llama2.c`, `micrograd`, `microgpt` [doc]. Each does one thing in as little code as possible, so a reader can hold it in their head.

In the hub: principle 1. An architecture is as small as its risks allow; every extra mechanism must name its risk.
