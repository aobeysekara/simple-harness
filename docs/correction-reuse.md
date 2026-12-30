# When can another session use a correction?

Two projects have the same three entries for one category of work. The open entries are worth twelve and three points. A cancelled entry is worth five.

| Project | What the report counts | Expected total |
| --- | --- | --- |
| A | Open work | 15 |
| B | Open and cancelled work | 20 |

The [faulty calculation](../examples/reuse_case/faulty.py) gives both projects twenty points. Excluding cancelled issues everywhere would fix A and break B. The [corrected calculation](../examples/reuse_case/model.py) reads the policy for each project.

## Run the example

Use Python 3.12 and a system with Unix file locking. From the repository root, choose a new output directory for each run.

```sh
uv run --locked --python 3.12 python -m examples.reuse_loop --directory .simple/reuse-demo
```

The script runs the faulty calculation, records the failed check, checks the fix and simulates approval under a separate reviewer account. It then changes the version of the project rules. The total stays the same. The evidence now refers to the previous version.

Look in `.simple/reuse-demo/operator/`. Each file shows what a fresh session can use at that point.

| File | What to look for |
| --- | --- |
| `before-contract-change.json` | The correction and the procedure that depends on it are available. |
| `stale.json` | Both need another check. Look for `needs_revalidation`. |
| `packet.json` | The validator and reviewer have checked both against the new version. |
| `other-project.json` | Project B gets neither item. |
| `unknown.json` | The session lacks facts needed to tell whether the rule applies. Look for `unknown_applicability`. |

The operator directory also contains credentials. Keep it private. The script writes a readable version of the approved guidance to `markdown/HANDOVER.md`. It prepares the comparison with a shared document but doesn’t run live agents.

## Record a correction

Use `post_update` to record the mistake and why the fix works. Include the goal in `goals` and supply `correction` with the following details.

- Identify the exact contribution you’re correcting. Include that revision and every supporting fact in `derived_from`.
- Set the scope, exclusions and required facts. The example covers analysis of Project A’s triage workload and excludes production use.
- Choose `knowledge` for a fact or `procedure` for a method. A procedure must cite the facts it depends on.
- Identify the code, inputs and test for each case by reference and SHA-256 digest. Set `propose_reuse` to true to request review for reuse.

The [example](../examples/reuse_loop.py) constructs both kinds of correction. A new reference to an old revision causes a conflict. An edit keeps inherited references at their existing revisions unless you explicitly update them.

## Check and approve

These command templates assume a local operator with access to the database. Run them from the installed environment. Replace uppercase arguments with your own values. Supply the appropriate token through `SIMPLE_TOKEN` for each role.

A validator chooses a reviewed manifest with a case ID and relative paths for the code, inputs and test. See the [example manifest](../examples/reuse_case/local-case.json).

```sh
simple --db DATABASE validate WORKSPACE CORRECTION_ID \
  --manifest case.json --evidence-directory .simple/runs --request-id check-1
```

SIMple checks the files against the declared digests and records the result. Keep the evidence directory for retries. Only run code you trust. The checker runs in a separate process with the operator’s permissions.

Once all checks pass, a different user from the author can approve the content and scope with reviewer credentials.

```sh
simple --db DATABASE review WORKSPACE CORRECTION_ID accepted \
  --revision REVISION --request-id approval-1 --approve-reuse
```

Ordinary acceptance covers the contribution. Reuse needs the explicit flag. Approval keeps the existing source restrictions in place.

A contributor can now ask for guidance.

```sh
simple --db DATABASE context WORKSPACE TASK workload \
  --facts '{"project":"A","workflow":"triage","identity":"issue-entry","purpose":"analysis"}' \
  --byte-budget 16384
```

Check `status` before using the result. For `insufficient_context`, inspect the reported issues. For `insufficient_budget`, request more space if available. A later failed check can withdraw guidance, so [check again before making a decision](../examples/clients/WORKFLOW.md).
