# Library

Published architectures. Each one is a standalone public git repository, linked here as a submodule by its GitHub URL ([ADR 0001](../docs/decisions/0001-hub-and-submodule-library.md)). How to take one for yourself: [README](../README.md#using-one-architecture-without-the-hub).

| Architecture | What it is for | Version | Repository |
|---|---|---|---|
| `argumaxima-arch` | the harness of ArguMaxima, my space for CV/ML work and learning: an orchestrator (a Claude project with local threads) and autonomous modules, `cv-lab` (working module with learning built in) and `cpp-lab` (learning module, C++ for an edge board); the project itself is a separate private repository in `project/` | v2.1.6 | [becesha/argumaxima-arch](https://github.com/becesha/argumaxima-arch) |
| `publisher-arch` | prepares public GitHub copies of my finished personal repositories: one-way export from a tag through a whitelist, a scan for private data, and a handoff file with the commands I run by hand; the private kit is a separate git in `project/` ([ADR 0010](../docs/decisions/0010-publisher-architecture.md)) | v1.0.3 | [becesha/publisher-arch](https://github.com/becesha/publisher-arch) |

Only architectures I chose to publish are listed here. Private architectures and dropped versions stay in my private hub.
