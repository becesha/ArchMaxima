# Knowledge

The hub's reference shelf: curated AI engineering material the architect uses when designing. It is not a wiki of Max's notes; that is Max's wiki, which the hub only reads ([ADR 0002](../docs/decisions/0002-one-wiki-and-knowledge-packets.md)).

## What goes here

| Folder | What |
|---|---|
| `domains/` | exam domains (Claude Certified Architect) as design checklists, each checked against current documentation |
| `patterns/` | named patterns with where they come from: LLM Wiki, autoresearch loop, progressive disclosure, and so on |
| `docs/` | digests of official documentation (Claude Code, Agent SDK, MCP), with the URL and the date checked |
| `papers/` | papers and long articles: claim, evidence, what it means for architectures |

Folders appear when their first page does.

## Rules for every page

- One topic per page. The title is a claim when possible.
- Every claim has a source label and a date: `[doc]`, `[paper]`, `[community]`, `[Max]`, `[measurement]`, `[Claude]`. Claude's interpretation is marked as such. Unverified is marked.
- Product facts (Claude, Claude Code, MCP) change fast: each page says when it was last checked against documentation.
- A contradiction between sources is recorded on the page, not resolved silently.
- One line per page in `knowledge/INDEX.md` once it exists.
