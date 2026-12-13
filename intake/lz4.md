# LZ4: not-relevant to the harness; a candidate library for the project on the board

Date: 2026-12-10. Link: https://github.com/lz4/lz4. Found by: Max (a post shared 2026-12-10). Status: closed.
Inputs read: GitHub REST API (repo, latest release), `README.md`, `LICENSE`, `lib/README.md`, all on 2026-12-10. Nothing was installed or run.

## What it is

A lossless compression library in C with a very fast decoder, plus a command line tool. Speed is tuned by an "acceleration" factor; LZ4_HC trades speed for ratio; dictionaries help small files.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | None for the harness: it is project code, not an agent tool. For the C++ embedded project: compressing synthetic data or logs on the board and on the way to the PC; a mature C codebase to read while learning | `README.md` [doc: github.com/lz4/lz4, 2026-12-10] |
| Overlap with what the hub has | none |  |
| Conflict with hub rules | none at the harness level; license split matters for the project: `lib/` is BSD 2-Clause, the CLI and tests are GPL-2.0-or-later | `LICENSE` |
| Maturity: age, pace, open issues | Created 2014, last push 2026-12-09, 16 open issues, latest release v1.11.1 (2026-11-10); builds with Make, CMake, Meson, Visual Studio | [measurement: GitHub API, 2026-12-10] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | Plain C library, no network, no auto-update. Embedded-friendly switches: `LZ4_FREESTANDING` (no libc, "embedded, bootloader"), `LZ4_HEAPMODE` (stack or heap), `LZ4_USER_MEMORY_FUNCTIONS`, `LZ4_DISTANCE_MAX` for small decoder memory | `lib/README.md` |

## Verdict

`not-relevant` for the harness. Passed to the project as a candidate: the agent of the C++ module may propose it once the board and its memory budget are known.

## What to take

For the project's ideas list: "LZ4 `lib/` in freestanding mode for synthetic data on the board; measure ratio and speed on the real board before choosing". The author's speed numbers (over 500 MB/s per core) are claims for desktop CPUs, not for a microcontroller.

## Max

