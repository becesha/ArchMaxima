# 0002. One wiki, fed by knowledge packets

Date: 2026-12-04. Status: accepted. Decided by: Max, in the project thread.

## Context

Max already has a working LLM wiki built on Karpathy's pattern at `<WIKI>/`, with its own architecture: immutable `raw/`, a `wiki/` written only by its agent, ingest, query and lint. The hub also produces knowledge: decisions, dead ends, evaluations, and every commit. Two wikis would drift apart.

## Decision

- Max's wiki is the one main wiki. Only its own architecture writes to it [Max].
- ArchMaxima reads the wiki and never writes there [Max]. Structure blocks writes; the rule is not left to a sentence in a prompt. Status 2026-12-14: the first mechanism, a `PreToolUse` hook (`vault-guard`), was replaced on 2026-12-07 by an `Edit` deny rule on the wiki path plus the sandbox: the wiki is never a working folder, so sandboxed commands cannot write it (`CLAUDE.md`, section Map).
- The hub's job is to write good raw material for the wiki. At the end of a large or long stage the architect proposes a knowledge packet; Max decides [Max]. This is an optional step between commits, because every commit is knowledge too [Max].
- A packet goes to `outbox/YYYY-MM-DD-<topic>/` in the format the wiki accepts for session records (`raw/library/own/`), in Russian, with a summary of the stage's commits. The architect ends with "Knowledge ready: <paths>", and Max hands the paths to the wiki agent [Max].
- The hub keeps its own `knowledge/` for curated, public AI engineering material (documentation, papers, domains, patterns). It is the hub's reference shelf, not a second wiki: no synthesis of Max's personal notes goes there.

## Consequences

- The wiki stays the single place where Max's knowledge is synthesized.
- `outbox/` is private and not in git: packets contain Max's verbatim replies.
- The hook catches file tools reliably and typical shell writes; a script that computes the path itself can slip through (known limit, inherited from ArguMaxima).

## Rejected

- A separate wiki inside the hub: two wikis, two truths.
- Reading the wiki only, without packets: the hub's experience would never reach the wiki.
