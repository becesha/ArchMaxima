# ArchMaxima

**English** · [Українська](README.uk.md) · [русский](README.ru.md)

An AI architecture for building AI architectures, and the library of the architectures it has built.

> I work mostly in the Claude desktop app (the Code tab). Everything here also works in Claude Code in a terminal.

## Map

```mermaid
flowchart TB
  subgraph HUB["ArchMaxima: the architect"]
    C["Conductor<br/>Claude project chat"] -->|brief| T["Local threads<br/>Claude Code"]
    T --> KB["knowledge/, intake/<br/>what the hub knows"]
    T --> TP["templates/<br/>skeleton of a new architecture"]
  end
  T -->|submodule| ARCH
  subgraph ARCH["argumaxima-arch: one architecture, its own repository"]
    O["Orchestrator<br/>rarely: design, reviews"] -->|plan files| M1["cv-lab<br/>CV/ML work with learning"]
    O -->|plan files| M2["cpp-lab<br/>learning C++"]
  end
  ARCH -->|clone, then git merge vN| W["My working copy<br/>+ project/, private"]
  M1 -->|records| W
  M2 -->|records| W
  W -->|feedback, harness requests| C
  style HUB stroke-width:3px
```

Open the parts: [conductor](prompts/) · [thread rules](CLAUDE.md) · [knowledge](knowledge/) · [intake](intake/) · [templates](templates/architecture/) · [argumaxima-arch](https://github.com/becesha/argumaxima-arch) ([orchestrator](https://github.com/becesha/argumaxima-arch/tree/main/orchestrator), [cv-lab](https://github.com/becesha/argumaxima-arch/tree/main/modules/cv-lab), [cpp-lab](https://github.com/becesha/argumaxima-arch/tree/main/modules/cpp-lab)). `project/` is private.

## Why it exists

I have been building AI harnesses for my own learning, development and testing projects for a long time. Over that time I collected many techniques, rules and lessons, and every new project meant writing them down again from scratch. ArchMaxima puts all of it in one repository, so a new architecture starts from everything I have already learned instead of a blank page, and gets built several times faster.

An *architecture* here is the AI engineering harness around a project: the instructions, rules, skills, hooks, permissions, records, templates and checks that let a Claude Code agent work on that project reliably. ArchMaxima designs the harness, never the project itself. The project is built later by the agent that moves into the harness.

## How to use this repository

Use it as a guide for building your own architect of AI architectures, not as a ready-made tool. It is tuned to one person's tasks and way of working, and a system like this does not fit into a single skill or plugin without losing what makes it work: the process, the decisions behind it and the records it keeps. Read how it is built, take what fits your work and adapt the rest.

Where to start:

| Read | What you get |
|---|---|
| [docs/process.md](docs/process.md) | the flows: new architecture, rebuild, review of a third-party tool, new version |
| [docs/principles.md](docs/principles.md) | the principles every mechanism has to justify itself against |
| [docs/decisions/](docs/decisions/) | the architecture decision records (ADR), with what was rejected and why |
| [prompts/architect-instruction/instruction-v3.md](prompts/architect-instruction/instruction-v3.md), [prompts/conductor-kit/](prompts/conductor-kit/) | the instructions of the conductor, the main chat that runs the architect |
| [CLAUDE.md](CLAUDE.md), [.claude/](.claude/) | the rules, skills, subagents and settings the working threads follow |
| [templates/architecture/](templates/architecture/) | what every new architecture starts from |
| [library/argumaxima-arch](library/) | a real architecture built here, in daily use |
| [library/publisher-arch](library/) | the publisher that prepares this public copy, built here too |

## How it works

ArchMaxima runs as a Claude project. Its main chat is the *conductor*: it plans with me, writes a brief for each piece of work and checks what comes back. The real work happens in local Claude Code threads on my PC, which follow this repository's `CLAUDE.md`, skills and settings ([ADR 0006](docs/decisions/0006-conductor-and-local-threads.md)).

```mermaid
flowchart LR
  Me((Me)) -->|task, decisions| C["Conductor<br/>main chat of the Claude project"]
  C -->|brief| T["Local thread<br/>Claude Code on my PC"]
  T -->|reads| K["knowledge/, intake/<br/>library/, templates/"]
  T -->|builds| A["Architecture<br/>its own git repository"]
  T -->|report| C
  A -->|submodule, tag vN| L["library/"]
```

Every architecture goes through the same gates: a brief, a plan built on official documentation first, then the community, then what the hub already knows; a threat model where every risk gets a mechanism; a check by a fresh reviewer; and a `v1` tag after my approval. Real work then tests it, and what it exposes goes into the next version.

## Two copies of every architecture

Each architecture lives in two copies.

- **The reference** is its own git repository, linked into `library/` as a submodule. Only the architect changes it, and every release gets a tag.
- **The working copy** is a clone of the reference in the real project folder, with the library as `upstream`. It is set up for that project (local paths, personal settings), and the project's own git sits inside it in `project/` ([ADR 0007](docs/decisions/0007-two-repositories.md)).

```mermaid
flowchart LR
  R["library/&lt;name&gt;<br/>reference, tags v1, v2, ..."] -->|clone, later git merge vN| W["project folder<br/>working copy + project/"]
  W -->|feedback notes, harness requests| AR["Architect<br/>next version"]
  AR -->|new tag| R
```

Changes travel both ways through plain git. A new release is merged into the working copy, and my own edits stay. Lessons from real work come back as feedback notes and harness requests, and the architect folds them into the next version of the reference ([process, flow 5](docs/process.md#5-new-version-of-an-architecture)).

## What is inside

| Folder | What it holds | Public |
|---|---|---|
| `CLAUDE.md`, `.claude/` | the architect's working rules: skills, subagents, settings | yes |
| `docs/` | vision, process, principles, decisions (ADR), conventions | yes |
| `knowledge/` | curated AI engineering knowledge, each page with its sources and a date | yes |
| `intake/` | review cards of other people's tools and projects, with a verdict | yes |
| `templates/` | the starting skeleton of every new architecture | yes |
| `prompts/` | the conductor's instructions and its kit | yes |
| `library/` | published architectures, each a submodule with its own repository | yes, as links |
| `inbox/`, `data/`, `outbox/` | my finds waiting for triage, private material, notes for my wiki | no, private |

The working records the harness writes are private and not in this copy: `STATE.md`, `docs/checkpoints/`, `docs/plans/`, the conductor's `misses.md` and interview log, and my notes in `data/`. Some texts here name them, and the intake cards also mention `cv-core` and `cv-cowork`, earlier private architectures, my private wiki pages, the research of my private ComfyUI lab and "Tone v1", my private foundation prompt (see the glossary). You will see those names, not the files. The hub texts name the library folders by their private paths, `library/argumaxima` and `library/publisher`; here they are `library/argumaxima-arch` and `library/publisher-arch`.

## The library

The public library holds only the architectures I chose to publish. Each one is a separate public repository, linked as a submodule by its GitHub URL; my private architectures and older versions stay on my machine.

| Architecture | What it is | Repository |
|---|---|---|
| `argumaxima-arch` | the harness of ArguMaxima, my space for CV/ML work and learning: an orchestrator and autonomous modules (`cv-lab`, `cpp-lab`) | [becesha/argumaxima-arch](https://github.com/becesha/argumaxima-arch) |
| `publisher-arch` | prepares public copies of my finished repositories: one-way export from a tag through a whitelist, a scan for private data, and a handoff with the commands I run by hand | [becesha/publisher-arch](https://github.com/becesha/publisher-arch) |

Get the hub with the library:

```bash
git clone --recurse-submodules https://github.com/becesha/ArchMaxima.git
```

## Using one architecture without the hub

Every architecture in `library/` is a standalone repository. Take your own copy and keep the library as `upstream`:

```bash
git clone <architecture-repo> my-copy
cd my-copy
git remote rename origin upstream
git switch -c mine v2.1.4
```

Customize your copy freely. When the library releases a new version:

```bash
git fetch upstream --tags
git diff v2.1.4 <next-tag>  # what changed in the library
git merge <next-tag>        # bring it into your copy, your edits stay
```

## Where this could go

The most realistic future for this repository is an open library of AI architectures, where other people add their own. I have postponed it on purpose. An architecture brings its own `.claude/` folder with hooks and settings, so anyone who opens it in Claude Code runs someone else's code, and every contribution would need a full security review. For now the library stays personal. If you have built an architecture you want to share, open an issue with a link to it. When there are enough, they will go into a separate list of links, each with a review card like the ones in [intake/](intake/).

## How this repository is published

I work in private repositories. This public copy is a one-way export: releases are copied here through a whitelist, checked for personal data and committed; the public history started fresh at the first release. Issues and pull requests are welcome as ideas; changes are made in the private repository and arrive with the next release ([CONTRIBUTING.md](CONTRIBUTING.md)).

## License

Code and configuration: Apache-2.0 ([LICENSE](LICENSE)). Texts: CC BY 4.0 ([LICENSE-docs](LICENSE-docs)).

## Inspiration

- Andrej Karpathy: [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (raw sources, wiki, schema), [autoresearch](https://github.com/karpathy/autoresearch) (the human edits the program, the agent edits one file, one metric), the nano projects (small and readable).
- The domains of the Claude Certified Architect exam, checked against current documentation.
- My earlier environments for CV, ComfyUI and a personal LLM wiki, rebuilt here from scratch.
