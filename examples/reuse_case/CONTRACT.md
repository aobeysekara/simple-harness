# Check the triage totals

The same cancelled entry belongs in Project B’s total and stays out of Project A’s. Read the cancellation policy from the contract supplied to each call.

An entry has four identifying fields. They are the project, workflow, issue ID and entry ID. A new export can reorder rows and assign different row numbers. Count identical entries once and reject conflicting copies.

The [ten cases](cases.json) cover both projects, changed row order, missing fields, conflicts and a row from the wrong project.

- [faulty.py](faulty.py) counts cancelled work in both projects. The [recorded run](faulty_replay.json) shows the two failures.
- [model.py](model.py) applies the supplied policy. Run the [checker](check.py) against it from the repository root.

```sh
uv run --locked python examples/reuse_case/check.py \
  examples/reuse_case/model.py examples/reuse_case/cases.json
```

The checker starts a separate process. Only run code you trust.

The exercise supplies a [brief](consumer/BRIEF.md), an [interface](consumer/API.md) and a fresh extract. Keep the expected answers separate from those files. The [reuse guide](../../docs/correction-reuse.md) explains the different handovers.
