# Vision

Status: version 2, 2026-12-04. Source: Max's brief in the project chat and the interview for instruction v2. Wording condensed by Claude, the ideas are Max's.

## Why

- Finally structure Max's AI projects: gather the old pipelines scattered across his PC into one place, rebuild them properly, and prepare them to show his experience and professionalism in AI engineering.
- Have one library folder with all of Max's AI engineering knowledge, worked examples and the tools he actually uses.
- Make a complex, modern architecture for any topic quickly: Max prepares a folder of topic data, and everything else (rules, documentation, past examples) is already in the hub.

## What the hub is

- **The conductor.** The main chat of Max's Claude project. It plans with Max, briefs threads on his PC, checks their results and keeps the records (ADR 0006).
- **The library.** Every architecture is a standalone tool in its own repository and, at the same time, a part of the hub as a git submodule. Nobody needs the whole hub to use one architecture.
- **The knowledge base.** Official documentation, papers, exam domains, patterns, past solutions, and other people's work that passed evaluation.
- **The intake.** Other people's tools, skills, papers and approaches, evaluated before they become data; the evaluations are public.

The bar for an architecture: something that looks like a commercial product, not a pet project.

## Local hub, public hub later

ArchMaxima is Max's local hub on his PC. Turning its prepared architectures into a public GitHub hub is a separate future architecture, built with the conductor's help.

Status 2026-12-14: superseded by ADR 0009 and ADR 0010. The hub is public since 2026-12-13; releases are prepared by the publisher architecture (`library/publisher`, public name `publisher-arch`).

## Two languages

Every file is English. Russian is for talking with Max and for his wiki; a Russian version of a file is made on request: [docs/conventions/languages.md](conventions/languages.md).

## What the hub is not

- Not the projects themselves. The conductor builds the harness; the agent that moves into it builds the project.
- Not a second wiki. Max's wiki stays the one main wiki; the hub only reads it and prepares packets for it.
- Not a dump. Every file answers one question and has a home; whatever is personal stays out of git.
