# Contributing

A useful bug report tells us what each session did and what the other session saw. For example, did a client miss an update after reconnecting, or did it see the same update twice?

Include the commit, Python version, smallest example you can reproduce and the result you expected. Use invented data. Leave out tokens, conversations, personal details, private URLs and database files. For a vulnerability, follow the [private reporting instructions](SECURITY.md#reporting).

## Check a change

From the repository root, use [uv](https://docs.astral.sh/uv/) and Python 3.12.

```sh
uv sync --locked --extra server --python 3.12
make test
make lint
uv run --locked --extra server simple-pilot
```

The pilot starts a local service, runs two scripted clients and stops the service. These checks need no model credentials. The [build guide](docs/alpha-release.md) covers the remaining distribution checks.

For a bug fix, add a test that fails without the fix. Keep fixtures small enough to ship with the source archive. If you change a collaboration rule, test it through the harness. Keep storage and transport imports out of the core.

## Open a pull request

Discuss larger changes in an issue first. Target `main` and keep unrelated changes separate. Explain the problem, what a user will see after the change, how you checked it and any limits.

Contributions need approval from `@aobeysekara`, passing quality checks and resolved review conversations. New commits dismiss earlier approvals. The owner retains direct push access.

Only contribute work you can share under the [MIT licence](LICENSE). Keep required third-party notices. Please discuss code and evidence respectfully.
