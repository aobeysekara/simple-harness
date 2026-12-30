# Build and check a local package

The repository is called `simple-harness`. The Python distribution is `simple-framework` and the import name is `simple_framework`.

Start from a clean checkout with Python 3.12. Run the [contributor checks](../CONTRIBUTING.md#check-a-change) first. Then build the wheel and source archive in `dist/`.

```sh
uv build
uv run --locked --extra server python scripts/check-dist.py
bash scripts/check-sdist.sh
bash scripts/check-core.sh
```

| Check | What it verifies |
| --- | --- |
| `check-dist.py` | Both packages have the expected version, licence and metadata. The script checks for common local paths, token files and databases. |
| `check-sdist.sh` | The extracted source includes what the tests need. The tests import the package from that copy. |
| `check-core.sh` | The wheel runs the reading group example and command line without the optional server libraries. It also checks the installed types. |

The [quality workflow](../.github/workflows/quality.yml) runs these checks on Linux. Local replay needs Unix file locking.

## Try the wheel

Use a separate environment so you test the installed wheel. This example uses the version in [pyproject.toml](../pyproject.toml).

```sh
uv venv --python 3.12 .simple/wheel-check
uv pip install --python .simple/wheel-check/bin/python \
  dist/simple_framework-0.1.0a1-py3-none-any.whl
.simple/wheel-check/bin/simple --help
```

Choose a fresh directory for the environment. This installs a local build of the alpha.

Before sharing a build, check the exact commit and its quality run. Record the SHA-256 digest of the file you share. Keep databases, tokens, conversations and local reports out of release files.
