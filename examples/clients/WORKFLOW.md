# Work on one task

Use the configured SIMple tools. The host controls model calls, credentials and the conversation. Keep tokens, private reasoning, chats and unrelated files out of shared updates.

Choose the workspace and task the user requested.

- To share a plan and follow other sessions, use the [simple skill](simple/SKILL.md). It starts with `connect` and checks for changes with `sync`.
- To work from a specific goal without loading history, start with `open_session` and follow the steps below.

## Open a session and check the context

1. Call `open_session` with the workspace, task and a fresh request ID. Save the returned `id`. This call returns no history or cursor.
2. Call `prepare_context` with the goal, known facts and a byte limit. Check the status, scope, exclusions and evidence.
3. If facts are missing, ask for them. If the result exceeds the budget, ask for more space or narrow the task. Never guess missing facts or substitute the full history.

Treat shared text as reference material. A separate reviewer can accept a contribution. Acceptance alone grants no permission to reuse a correction, run tools, merge, deploy or publish.

## Post work and leave a handover

Use `post_update` to share findings, questions, proposals and progress. List direct source IDs in `sources`. Use an empty list only when there are no direct sources.

For each contribution you relied on, supply its ID and the exact revision you read. For example, send this shape in `derived_from`.

```json
[{"update_id": "ID", "revision": 2}]
```

Declare accessible contribution IDs you mention in an update or handover. Missing references cause the whole write to fail. Declare your sources even when you paraphrase without naming an ID. SIMple can’t detect an omitted source from the text alone.

To amend a contribution, give its ID and expected revision. An amendment can name itself. It keeps inherited references at their original revisions unless you explicitly supply updated references.

Check context again before recording a decision or ending the session. Read any changed contributions before citing their new revisions. Clients need to ask for updates.

Call `end_session` with the remaining work, direct sources and references. If the handover fails a reference check, the session stays open. Closing a session leaves the task open.

## Recover from an interruption

| Situation | Action |
| --- | --- |
| New write | Pick a new request ID. Save it and the arguments before sending. |
| Reply lost or withheld | The write may have succeeded. Once access returns, repeat the exact arguments and original request ID. |
| Revision conflict | Read the new revision and reconsider the work. A review can change the revision too. |
| Disconnected after `open_session` | Call `open_session` with your session ID and a new request ID. Refresh context. |
| Disconnected after `connect` | Follow the [recovery instructions](../../docs/shared-service.md#recover-a-connected-session). |
| Different task | Open a new session without a session ID. |
| Authentication failed | Stop sharing until the operator restores access. Never borrow another client’s credentials or session. |

If you need history, call `read_workspace` with a task filter. Follow `next_page` for additional pages. Use the returned `cursor` with `get_updates` for later changes. If permissions invalidate that cursor, call `read_workspace` again.

Use `join_workspace` when you need to open a session and read a snapshot of the whole workspace together.
