# Documentation assets

These files record an earlier version of the examples. For current commands, run the following from the repository root.

```sh
uv run --locked simple --help
uv run --locked --extra server simple-pilot
```

- [harness.svg](harness.svg) shows how clients reach the harness and SQLite. The [design notes](../architecture.md) explain which checks the harness performs.
- [pilot.png](pilot.png) displays [output from a scripted run](pilot-output.txt). The pilot uses a temporary service without calling a model.
- [cli.png](cli.png) displays [earlier command help](cli-output.txt). It predates `setup`, `connect` and `sync`.

The terminal images use an HTML template to display the captured text. Keep credentials, operator paths and private conversations out of examples.
