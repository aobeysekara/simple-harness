# Use SIMple from Python

This example starts two sessions. One asks how to count cancelled issues. The other sees the question the next time it checks for changes.

From the repository root, run `uv sync --locked --python 3.12`. Save the example as `example.py` and run `uv run --locked python example.py`. It uses a temporary database, so you can run it again.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from simple_framework import Administration, Harness, authenticate
from simple_framework.sqlite import SQLiteRepository

with TemporaryDirectory() as directory:
    with SQLiteRepository(Path(directory) / "report.sqlite3") as db:
        admin = Administration(db)
        admin.create_workspace("report", "Issue report")
        admin.create_task("report", "shared", "Check the total")
        first = admin.register_client("sam", "reporter", "local", "contributor")
        second = admin.register_client("sam", "tester", "local", "contributor")
        admin.set_membership("report", "sam", True)

        harness = Harness(db)
        reporter = authenticate(db, first)
        tester = authenticate(db, second)
        report = harness.connect(reporter, "report", "Check totals", "start-report")
        tests = harness.connect(tester, "report", "Write tests", "start-tests")

        harness.post_update(
            reporter,
            report.session_id,
            kind="question",
            text="Should the total include cancelled issues?",
            request_id="ask-1",
            sources=[],
        )
        page = harness.sync(tester, tests.session_id, tests.cursor)
        question = page.updates[0]
        print(question.text)
        harness.end_session(
            tester,
            tests.session_id,
            request_id="end-tests",
            handover="Confirm the cancellation rule before setting the expected total.",
            sources=[],
            derived_from=[{"update_id": question.id, "revision": question.revision}],
        )
```

You should see the question once.

```text
Should the total include cancelled issues?
```

The example runs both clients in one process under one user. For independent clients, [run the service](shared-service.md#work-on-one-project) and keep the database and tokens private.

## Choose how to start

| You need | Start with | Continue with |
| --- | --- | --- |
| Other sessions’ plans and recent changes | `connect` | `sync` with the session ID and the cursor of the last page you processed |
| A session without history | `open_session` | `prepare_context` with a task, a goal and the facts you know |
| A snapshot of the workspace | `join_workspace` | `read_workspace` for more pages and `get_updates` for later changes |

The example starts with an empty task. In a busy workspace, process the updates from `connect` before passing its cursor to `sync`. Keep reading while `has_more` is true. See [recovery after a disconnect](shared-service.md#recover-a-connected-session).

The empty `sources` lists mean there are no direct sources. Supply registered source IDs when you use them. The handover depends on the question, so `derived_from` cites the exact revision the tester read.

The call to `end_session` saves the handover and closes the tester’s session. The task stays open.

## Handle a failed write

Save the arguments and request ID before sending a write. If you lose the reply, repeat that exact request. Changing the ID risks recording the same work twice.

| Exception | What to do |
| --- | --- |
| `Conflict` | For an old revision, read the new one and reconsider the change. For a retry with changed arguments, recover the original request. |
| `AccessDenied` | Stop sharing and check the client’s credentials, membership and source permissions. |
| `InvalidRequest` | Check the fields and references you supplied. |

All three inherit from `HarnessError`. Each operation manages its own transaction. Leave calls to the harness outside any transaction you open yourself.

The package includes type information. Import record types from `simple_framework.domain`. The [storage interface](../src/simple_framework/ports.py) defines what a repository must provide.
