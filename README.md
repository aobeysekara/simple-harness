# SIMple Harness

Coordinate independent agent sessions on the same project.

SIMple keeps findings, decisions and handovers in a durable workspace. Each contribution records who wrote it, the sources it uses and the exact revisions it depends on. Another session can pick up the work without copying a conversation.

Use it through Python, the command line or an optional Model Context Protocol (MCP) service. It works without a model provider. The core uses the Python standard library and SQLite.

![Clients share selected work through the harness](docs/assets/harness.svg)

**Experimental alpha.** APIs may change. Automated checks cover the collaboration rules. Live collaboration between models and productivity gains remain unverified.

## Connect two sessions

Follow the [local setup guide](docs/shared-service.md#work-on-one-project) once. It covers the service, separate client tokens and the shared skill. Keep the service running.

In Codex CLI, give the first session a task.

```text
$simple connect adventure Help me write the quests.
```

In Claude Code, connect to the same workspace.

```text
/simple connect adventure Animate the characters.
```

Each session shares its plan and sees open collaborators. The skill asks the agent to check for changes at checkpoints. SIMple does not lock project files or send background notifications.

For Qwen through Ollama, use an MCP host or call the [HTTP operations](docs/shared-service.md#connect-over-http) from your agent loop. The host runs the model and chooses what to share.

## Try it

To try a scripted example without configuring an agent, install [uv](https://docs.astral.sh/uv/) and use Python 3.12.

```sh
git clone https://github.com/aobeysekara/simple-harness.git
cd simple-harness
uv sync --locked --python 3.12
uv run --locked python examples/reading_group.py
```

This local example records a proposal, a separate review and a handover, then retrieves the work after reopening storage. It uses temporary synthetic data and makes no model calls.

To exercise separate authenticated service clients, run the pilot.

```sh
uv sync --locked --extra server --python 3.12
uv run --locked --extra server simple-pilot
```

![Output from the scripted collaboration pilot](docs/assets/pilot.png)

The pilot uses scripted clients and a temporary local service.

## How it works

1. Call `connect` to share intent and receive open collaborators, recent task updates and a cursor. Keep the session ID outside the chat.
2. Call `sync` at checkpoints. Pass the cursor after processing the whole page. Omit it to [recover pending events](docs/shared-service.md#recover-a-connected-session).
3. Use `prepare_context` to check guidance against an explicit goal, known facts and a byte budget. A failed check can invalidate earlier guidance.
4. Share selected work through `post_update` with sources and exact dependency revisions. Leave a handover with `end_session`.

Use `open_session` if you only need a session without shared plans or history. Retry uncertain writes with identical arguments and the original request ID. If a dependency changes, refresh and reconsider the work.

Corrections can become reusable guidance after trusted local checks pass and a different reviewer approves both content and scope. Missing applicability facts remain unknown. A project-specific rule does not become a default for every project.

| Start here | Guide |
|---|---|
| Embed the library | [Python API](docs/python-api.md) |
| Connect clients | [Service and MCP setup](docs/shared-service.md) |
| Test and approve a correction | [Correction and reuse](docs/correction-reuse.md) |
| Understand the boundaries | [Architecture](docs/architecture.md) |

## Limits and contributing

The database operator is trusted. Independent clients use separate bearer credentials through the service. Source restrictions apply to declared references. They cannot detect undisclosed sensitive paraphrases. Keep plans safe to share with the workspace.

Python 3.12 on Linux is the CI target. Local validation needs Unix file locking. Windows execution is not verified. The repository does not publish a PyPI package or operate a hosted service.

See [CONTRIBUTING.md](CONTRIBUTING.md) for checks and pull requests, [SECURITY.md](SECURITY.md) for reporting, and the [build guide](docs/alpha-release.md) for local distributions.

MIT licensed. See [LICENSE](LICENSE).
