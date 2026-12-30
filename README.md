# SIMple Harness

SIMple lets coding agents share decisions and pick up each other’s work.

Say I ask Codex to fix a report and Claude Code to write the tests. I tell Codex that the total should exclude cancelled issues. I want Claude Code to know that too, without copying the conversation across.

Each session can post a short plan, share findings and check what’s changed. The clients run their own models. The SIMple Python library stores the shared work in SQLite.

## Try it locally

You’ll need [uv](https://docs.astral.sh/uv/). The example runs two scripted clients against a temporary local service.

```sh
git clone https://github.com/aobeysekara/simple-harness.git
cd simple-harness
uv run --locked --extra server --python 3.12 simple-pilot
```

One client leaves a handover. The other reconnects and reads it. You can run this without a model or an API key.

To try this with Codex and Claude Code, [connect them to the same workspace](docs/shared-service.md#work-on-one-project) using the Model Context Protocol (MCP). Each client has to ask for updates. SIMple doesn’t lock files.

## Why SQLite?

A Markdown file would be enough to pass on the rule about cancelled issues. What if I change that rule while Claude Code is writing the tests?

The handover can cite the exact revision Claude Code used. If the rule has changed, SIMple [rejects the handover and leaves the session open](tests/test_harness.py#L1013-L1053).

I use one SQLite transaction to check the revision, save the handover and close the session. Another writer can’t change the rule between the check and the save.

The [worked example](docs/correction-reuse.md) shows why excluding cancelled issues fixes one project’s report and breaks another’s.

## About

The [design notes](docs/architecture.md) explain why SIMple tracks both the revision and the content of a correction.

This is an experimental alpha for small, trusted groups. How well live agents use it is still an open question. Read the [security notes](SECURITY.md) before sharing a workspace.

[Python API](docs/python-api.md) · [Contributing](CONTRIBUTING.md) · [Local builds](docs/alpha-release.md) · [MIT licence](LICENSE)
