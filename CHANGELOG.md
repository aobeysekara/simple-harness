# Changelog

## 0.1.0a1

First experimental alpha. The Python API and commands may change.

- Sessions can share plans, check for overlapping work and recover missed updates after reconnecting.
- Each contribution records the author, client, declared sources and the revisions it depends on. Edits retain earlier revisions.
- A client that loses a reply can repeat the original request without saving the same contribution twice.
- A reviewer can accept or reject a specific revision. Reusing a correction on another task also requires passing checks and approval of its scope.
- Clients can ask for guidance that fits a byte limit. A failed check can withdraw earlier guidance.
- The Python library and command line use SQLite. Independent clients can connect through an optional service using HTTP or the Model Context Protocol.

See the [build guide](docs/alpha-release.md) to try the wheel locally.
