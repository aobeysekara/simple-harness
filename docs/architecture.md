# Design notes

Approval applies to one revision of a contribution. SIMple keeps that revision in the history even after the author edits it.

Each client runs its own model and chooses what to share. A session belongs to one user, client and task. Disconnecting leaves the session open. Closing it leaves the task open for someone else.

Local Python code and the command line call the same [harness](../src/simple_framework/harness.py). Independent clients reach it through a service that authenticates each request over HTTP or the Model Context Protocol (MCP).

The harness uses a small [storage interface](../src/simple_framework/ports.py). The [SQLite implementation](../src/simple_framework/sqlite.py) keeps the current records and an ordered history of changes. The collaboration rules only need the Python standard library.

## What did the reviewer approve?

Take a decision about a report. The author proposes excluding cancelled issues. A reviewer accepts it. Later the author changes the rule.

| Revision | Change | What a fresh session gets for this task |
| --- | --- | --- |
| 1 | The author proposes a decision | The proposal appears in recent updates. |
| 2 | The reviewer accepts it | The decision can now appear in task context. |
| 3 | The author edits it | The new proposal needs review. The old approval stays in the history. |

I keep two questions separate. `sync` answers “What changed?” A client calls `prepare_context` to ask “What applies to this task?”

The second call checks access to the declared sources. It selects task questions, accepted decisions and relevant corrections using the goal and facts the client supplied. If an item won’t fit with its evidence, SIMple leaves it out and reports that the byte limit was too low.

Review requires a different user with reviewer credentials. Two clients running under my account can share work, but neither can approve my contribution.

## Why track the content as well as the revision?

Accepting a correction creates a revision. If a passing check only applied to the previous revision, approval would immediately invalidate the check.

I tie the check to a hash of the content, including its scope and dependencies. Recording the review leaves that hash alone. Editing the correction changes it.

To [reuse a correction](correction-reuse.md), a reviewer must explicitly approve its scope and the validator’s checks must pass. A later failure matters even if nobody edits the text. SIMple preserves the earlier approval and withholds the correction from new context.

## What if the reply gets lost?

Suppose I submit a decision and lose the connection before I get a reply. While I’m offline, a check fails on a correction I cited.

If I repeat the exact request, I want to find out whether SIMple saved my decision. If I submit a new decision, I want SIMple to check the evidence again.

SIMple saves the decision, history, receipt and audit record together. An identical retry with the original request ID returns the saved revision after checking current permissions. A new submission citing the failed correction gets a conflict.

The [reuse test](../tests/test_reuse.py#L480-L520) exercises both outcomes. The [service guide](shared-service.md#recover-a-connected-session) explains how a client recovers missed updates.

SQLite serialises transactions. Some reads scan the full history, and receipts, cursors and audit records have no expiry. A change to access policy can invalidate cursors across workspaces. Keep those limits and the [trust assumptions](../SECURITY.md) in mind when deciding where to run SIMple.
