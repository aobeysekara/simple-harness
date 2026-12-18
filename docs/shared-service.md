# Connect clients

The service owns the database. Each client receives its own token and connects through HTTP or MCP.

## Work on one project

For one person using several clients, create a private directory outside the project. Run these commands from the harness checkout.

```sh
uv sync --locked --extra server --python 3.12
project="$HOME/.simple/adventure"
uv run --locked --extra server simple setup adventure --directory "$project" --client codex --client claude --client qwen
uv run --locked --extra server simple-serve --db "$project/workspace.sqlite3"
```

Setup creates the workspace, a task named `shared` and separate contributor tokens for one user. It refuses an existing directory. Keep the database and token directory private. Use separate users for independent review.

Configure the [Codex connection](../examples/clients/codex.toml) or [Claude Code connection](../examples/clients/claude.mcp.json) once. Copy the [simple skill](../examples/clients/simple/SKILL.md) into each host's skills directory from the checkout.

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
cp -R examples/clients/simple ~/.agents/skills/
cp -R examples/clients/simple ~/.claude/skills/
```

Start each client in its own terminal with only its own token.

```sh
SIMPLE_TOKEN="$(cat "$HOME/.simple/adventure/codex.token")" codex
SIMPLE_TOKEN="$(cat "$HOME/.simple/adventure/claude.token")" claude
```

Give each parent session its own instruction.

```text
$simple connect adventure Write the quests and coordinate the wave action.
/simple connect adventure Animate the characters and coordinate the wave action.
```

## Connect over HTTP

For Qwen through Ollama, use a host with MCP tools or call the HTTP operations from your agent loop. Send JSON requests to `http://127.0.0.1:8000` with `Authorization: Bearer TOKEN`. Keep the bearer token in the host.

Start with `POST /api/connect`. Generate a unique request ID for each new session.

```json
{"workspace_id":"adventure","intent":"Animate characters","owns":["animation"],"collaborates_on":["wave"],"request_id":"unique-start-id"}
```

Save the returned session ID and cursor. After processing the response, call `POST /api/sync`.

```json
{"session_id":"SESSION_ID","cursor":"CURSOR"}
```

A new connection returns the latest ten permitted contributions on this task and flags older work. Sync returns up to ten events per call. Continue with the returned cursor while `has_more` is true. Open peers may be offline. Their declarations describe plans and grant no exclusive rights. Use `prepare_context` to check guidance before acting on it.

## Recover a connected session

Store the session ID outside the conversation. Pass the cursor to `sync` only after processing the whole page. This acknowledges the page. The service saves the furthest acknowledged position per session. A cursor from another session cannot advance it.

If you lose the initial response or session ID, repeat the exact original `connect` request. This returns recent history at the saved checkpoint.

After losing a sync response or cursor, call `sync` with only the session ID. It returns the plan and replays unacknowledged events under current permissions. Process pending pages before making decisions.

Repeated delivery is possible. Deduplicate contributions by ID and revision. Deduplicate validation events by run ID. Save the request ID and arguments before a write so a lost response can be retried exactly.

Check `overlaps` for matching responsibilities. Matching ignores case and surrounding whitespace. Compare plans for broader conflicts. These checks do not lock files.

The `validations` list includes permitted checks on this task and approved reusable guidance from other tasks. An amendment elsewhere can set `refresh_context` without including another task's text. Refresh guidance before using it. In `get_updates`, a validation event carries the original revision and a separate `validation` field.

## Start the reading group demo

```sh
uv sync --locked --extra server --python 3.12
uv run --locked simple demo setup --directory .simple/demo
uv run --locked --extra server simple-serve --db .simple/demo/workspace.sqlite3
```

Setup creates workspace `reading`, task `first-week`, and separate Alice, Bob and reviewer token files. It refuses an existing directory. The service listens at `http://127.0.0.1:8000/mcp` by default.

Load only the participant's token into the terminal that launches their client:

```sh
export SIMPLE_TOKEN="$(cat .simple/demo/alice.token)"
```

Use `bob.token` for the other participant. Keep `reviewer.token` out of agent environments. Do not copy the database or token directory into a shared workspace.

## Configure MCP

The repository includes [Codex TOML](../examples/clients/codex.toml) and [Claude Code JSON](../examples/clients/claude.mcp.json) examples. Both use an environment variable rather than an embedded token. For other hosts, configure an authenticated HTTP MCP connection to the same endpoint.

Give clients the [workspace instructions](../examples/clients/WORKFLOW.md). For bounded work:

1. Call `open_session` with the workspace, task and a request ID.
2. Call `prepare_context` with the task's goal, known facts and a byte budget.
3. Post selected contributions using exact references.
4. Refresh context at checkpoints and leave a handover through `end_session`.

The server also exposes `join_workspace`, `read_workspace` and `get_updates` when history is explicitly needed. Session opening does not require paging through history. Clients discover operation schemas through MCP.

HTTP uses the same operation names at `POST /api/OPERATION`. Include `Authorization: Bearer TOKEN`. Review is separate: `POST /api/review_update` requires a different user's reviewer credential and is not an agent tool.

## Separate machines

Use an encrypted tunnel to the operator's loopback service, or an HTTPS reverse proxy. For example:

```sh
ssh -N -L 8000:127.0.0.1:8000 user@service-machine
```

Give the tunnel account forwarding access without database access. Each participant still needs a separate harness token.

For an HTTPS proxy, start the service with `--public-url https://simple.example.org`. Preserve Host and Authorization headers. The operator manages certificates and proxy configuration.

## Check the connection

```sh
uv run --locked --extra server simple-pilot
```

![Scripted service checks](assets/pilot.png)

The screenshot renders output from a real local run. The pilot uses two scripted clients, review, retries, reconnection and revocation. It stops its temporary service afterwards. It does not run models or demonstrate two-person usability.

A withheld response may follow a committed write. Retry identical arguments with the same request ID. If permissions change, refresh context; if authentication fails, stop until access is restored. See [SECURITY.md](../SECURITY.md).
