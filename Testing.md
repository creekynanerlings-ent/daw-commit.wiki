# Testing

```sh
uv run ruff check src tests scripts   # lint, including docstrings on every function and class
uv run mypy                           # type check
uv run pytest -n auto                 # unit, golden and format tests
(cd ui && npm test && npm run check)  # the app page
ctest --test-dir build/plugin         # the plug-in (after building it)
```

## What's where

| Folder | What it tests |
|--------|---------------|
| `tests/unit/` | Each package of the engine, mirroring `src/dawcommit` (`als`, `cli`, `diff`, `merge`, `platform`, `project`, `server`, `store`). Property tests use Hypothesis. |
| `tests/golden/` | `formats.json`, made by the Go original: the exact bytes R3V writes for records, trees, blobs and chunks. The Python port must match them. **Never edit it by hand.** |
| `tests/oracle/` | Runs the Go `r3v` binary next to `dcm` on the same projects (`pytest -m oracle`, skipped when `r3v` isn't built). |
| `ui/src/lib/*.test.ts` | The app page (Vitest, Testing Library). |
| `plugin/tests/` | The plug-in's unit tests, and the VST3 SDK's validator. |

## The R3V oracle

```sh
(cd upstream/r3v && go build -o ../../bin/r3v ./cmd/r3v)
uv run pytest -m oracle
```

To make the golden file again after the R3V submodule moves: `cd upstream/r3v && go run ./tools/pyport > ../../tests/golden/formats.json`. CI checks it matches.

## CI

`.github/workflows/ci.yml` runs on every push and pull request, on macOS and Windows:
- the lint, type and test steps, with an **85% coverage floor**
- the app page's checks, and that its committed build is current
- the plug-in and both installers (`installers.yml`); on the Mac, both engines, and the plug-in's tests and the VST3 validator again as Intel under Rosetta
- the oracle tests against Go R3V

The macOS jobs run on a self-hosted runner, the maintainer's own Mac (labels `self-hosted`, `macOS`, `ARM64`): GitHub's hosted Apple Silicon Macs stopped picking up jobs in December 2026. Pull requests from forks never get the macOS jobs, so strangers' code doesn't run there. The Mac job deletes its build afterwards, to save that Mac's disk.
