# Architecture

DAW Commit has three parts, all in [the repo](https://github.com/creekynanerlings-ent/daw-commit):

| Part | Where | What it is |
|------|-------|------------|
| **Engine** | `src/dawcommit` (Python) | The version control: R3V's format, Live Set diff and merge, the `dcm` command line, and the app's server (`dcm serve`). |
| **App page** | `ui/` (Svelte, TypeScript, Vite) | The web page the plug-in shows. Its build is committed in `src/dawcommit/server/web`, so the engine needs no Node. |
| **Plug-in** | `plugin/` (C++, Steinberg VST3 SDK, CHOC web view) | The VST3 that sits on a track in Live. It carries a frozen copy of the engine (PyInstaller) and shows the app page in a web view. |

## How they talk

1. Live loads the plug-in. When its window opens, it checks whether the engine answers on `127.0.0.1` (`GET /api/version`); if not, it starts the bundled engine as `dcm serve --port <port> --idle-exit <seconds>` (`plugin/src/engine.cpp`).
2. The web view loads the app page from the engine. The page calls the engine's JSON API (`src/dawcommit/server/app.py`, client in `ui/src/lib/api.ts`).
3. The API runs the same code as the command line: each request becomes a `dcm` command with `--json` (`src/dawcommit/cli`).
4. The engine stops on its own a while after the last request (`--idle-exit`), so it ends after Live closes.

**Rewriting files while Live is open.** Live keeps the open set in memory and would save it over rewritten files. So for switch, go to, merge, undo and discard, the engine hands off (`server/livehandoff.py`): it opens a blank placeholder set in Live, waits until Live has closed the project's set and the files stop changing, runs the command, and opens the set again.

## The engine, package by package

| Package | What's in it |
|---------|--------------|
| `store/` | R3V's storage: the content-addressed object store, zstd blobs, content-defined chunks for big files, folder trees, and the version record (`manifest.py`). |
| `als/` | Live Sets: a byte-exact XML tree, loading and saving `.als`, fingerprints that ignore view state, the overview, and the checks Live relies on. |
| `diff/` | What changed: per-track diffs of Live Sets, change weights, and a line diff for text. |
| `merge/` | Three-way merges: Live Sets track by track (`merge.py`) and value by value inside a track (`deep.py`), and text files line by line. |
| `project/` | The repository in a project folder: status, commit, checkout, branches, parking, merging, undo, the history, rules (`.r3v.yaml`), the project check and verify. The `Repo` class is put together from one mixin per module. |
| `cli/` | The `dcm` command line; every command takes `--json`. |
| `server/` | The app's server, background backups, the hand-off with Live, and the list of projects. |
| `platform/` | File locks, finding the set open in Live, opening files. |
| `goconv.py`, `gojson.py` | Go's number conversions and JSON output, so records hash exactly as R3V's Go code makes them. |

Every function and class has a docstring, and the complex code has comments: start reading from [`project/repo.py`](https://github.com/creekynanerlings-ent/daw-commit/blob/main/src/dawcommit/project/repo.py) and [`cli/main.py`](https://github.com/creekynanerlings-ent/daw-commit/blob/main/src/dawcommit/cli/main.py).

## On disk

A project folder gets one hidden folder, `.r3v`: the objects (file contents), version records, branches, the index of file hashes, and parked changes. See [R3V Compatibility](R3V-Compatibility).
