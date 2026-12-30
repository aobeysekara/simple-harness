# Connect two clients

Give each client a token for the same workspace. Both clients talk to the service over HTTP or the Model Context Protocol (MCP). Only the operator needs the SQLite file.

## Work on one project

Start in the repository root with [uv](https://docs.astral.sh/uv/) installed. This example uses a workspace called `report`. Keep the database and tokens outside the checkout.

Run setup once. Choose a new directory. Setup refuses to overwrite an existing one.

```sh
uv sync --locked --extra server --python 3.12
uv run --locked --extra server simple setup report \
  --directory "$HOME/.simple/report" --client codex --client claude
```

This creates a task called `shared` and two contributor tokens for one user. You can add `--client qwen` to the setup command for a third client. Review needs a different user with reviewer credentials.

Start the service and leave this terminal open. Use the same command to restart it.

```sh
uv run --locked --extra server simple-serve \
  --db "$HOME/.simple/report/workspace.sqlite3"
```

Add the [Codex settings](../examples/clients/codex.toml) and [Claude Code settings](../examples/clients/claude.mcp.json) to the respective hosts. Both read `SIMPLE_TOKEN` from the environment and use `http://127.0.0.1:8000/mcp` by default.

Install the [shared skill](../examples/clients/simple/SKILL.md) once. If you already have a skill named `simple`, compare it with the example before copying.

```sh
mkdir -p "$HOME/.agents/skills" "$HOME/.claude/skills"
cp -R examples/clients/simple "$HOME/.agents/skills/"
cp -R examples/clients/simple "$HOME/.claude/skills/"
```

Open a second terminal in the project you want to work on. Start Codex.

```sh
SIMPLE_TOKEN="$(cat "$HOME/.simple/report/codex.token")" codex
```

Give it a task.

```text
$simple connect report Check whether the report counts cancelled issues.
```

In a third terminal, start Claude Code in the same project.

```sh
SIMPLE_TOKEN="$(cat "$HOME/.simple/report/claude.token")" claude
```

Ask it to work on the tests.

```text
/simple connect report Write tests for how the report handles cancelled issues.
```

The second client should see the first session’s plan. The first client can check for changes with `sync`. An open session can be offline. Check the plans before editing the same file. Matching responsibilities appear in `overlaps`, but the service doesn’t lock files.

## Connect over HTTP

A client without MCP support can call the same operations at `POST /api/OPERATION`. For example, an agent loop using Qwen through Ollama can send the following requests.

Use `http://127.0.0.1:8000` as the base URL. Send JSON and set `Authorization: Bearer TOKEN` in the host. Keep the token out of prompts.

Send this body to `POST /api/connect`. Pick a unique request ID for each new session.

```json
{
  "workspace_id": "report",
  "intent": "Check the report totals",
  "owns": ["totals"],
  "collaborates_on": ["cancelled issues"],
  "request_id": "check-totals-1"
}
```

The response contains up to ten recent contributions you can read on this task. If `older_updates` is true, you can request earlier work with `read_workspace`.

Save the session ID and cursor outside the conversation. After processing the whole page, send the returned values to `POST /api/sync`.

```json
{"session_id": "SESSION_ID", "cursor": "CURSOR"}
```

Each call returns up to ten events. Continue while `has_more` is true. Use `prepare_context` before relying on earlier advice.

Reviewers use `POST /api/review_update` with their own credentials. The service keeps review out of the MCP tools.

## Recover a connected session

Returning a cursor acknowledges its page. SIMple saves the furthest point that session has acknowledged.

| What went wrong | What to do |
| --- | --- |
| You lost the initial reply or session ID | Repeat the original `connect` request with the same arguments and request ID. |
| You lost a page or a permission change invalidated the cursor | Call `sync` with just the session ID. Process pending pages before making a decision. |
| A write timed out or the service withheld its reply | The write may have succeeded. Retry with the original request ID and identical arguments once you have access. |
| Authentication failed | Stop sharing until the operator restores access. |

A page can arrive twice. Identify a contribution by its ID and revision. Identify a check by its run ID.

Check `validations` for new results, including checks on approved guidance from other tasks. If `refresh_context` is true, call `prepare_context` again. A change elsewhere can affect your work without revealing the other task’s text.

For a session opened with `open_session`, follow the [client workflow](../examples/clients/WORKFLOW.md). It uses a different recovery procedure.

## Start the reading group demo

To try separate contributor and reviewer accounts, use the reading group example. Stop any service already using port 8000. Run the first command once.

```sh
uv run --locked --extra server simple demo setup --directory "$HOME/.simple/reading"
uv run --locked --extra server simple-serve \
  --db "$HOME/.simple/reading/workspace.sqlite3"
```

Use workspace `reading` and task `first-week`. Start each client with its own `alice.token` or `bob.token` from the demo directory. Reserve `reviewer.token` for Bob’s separate review of Alice’s work. Keep it out of agent environments.

## Separate machines

Keep the service on the operator’s loopback address and use an encrypted tunnel. For example, run this on the client machine.

```sh
ssh -N -L 8000:127.0.0.1:8000 user@service-machine
```

The forwarding account only needs access to the service port. Each client still needs its own token.

If you use an HTTPS reverse proxy, start the service with `--public-url https://simple.example.org` using your public URL. Preserve the Host and Authorization headers. The operator manages certificates and proxy configuration. See the [security notes](../SECURITY.md).

## Check the connection

The pilot starts its own temporary service. It uses two scripted clients and a separate reviewer account. It makes no model calls. To check a running workspace, connect both clients and confirm that the second can see the first session’s plan.

```sh
uv run --locked --extra server simple-pilot
```

The last few lines of a successful run look like this.

```text
PASS handover recovered after reconnect
PASS revoked client denied
PASS demo client access restored
PASS local collaboration pilot; service stopped
```
