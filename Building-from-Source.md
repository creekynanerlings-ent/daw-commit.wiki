# Building from Source

You need [uv](https://docs.astral.sh/uv/) (Python 3.11+), Node 22 for the app page, and CMake with a C++ compiler for the plug-in (Xcode on a Mac, Visual Studio on Windows). Go is only needed for the R3V oracle tests.

## The engine

```sh
git clone --recurse-submodules https://github.com/creekynanerlings-ent/daw-commit.git
cd daw-commit
uv sync
uv run dcm version
```

`upstream/r3v` is the Go original, a git submodule: the spec and a test oracle. If you cloned without it: `git submodule update --init`.

## The app page

```sh
cd ui && npm install
npm run dev        # with `dcm serve` running: live reload at http://localhost:5173
npm run build      # into src/dawcommit/server/web
```

The build in `src/dawcommit/server/web` is committed, so `dcm serve` needs no Node. CI fails if it doesn't match the sources: run `npm run build` and commit it with any change to `ui/`.

## The plug-in

```sh
uv run python scripts/build_engine.py                # the engine, frozen with PyInstaller
cmake -S plugin -B build/plugin -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/plugin                           # -> build/plugin/VST3/Release/DAW Commit.vst3
ctest --test-dir build/plugin                        # unit tests and the VST3 SDK's validator
```

CMake fetches Steinberg's VST3 SDK and CHOC. To try the plug-in without Live, run the SDK's editor host:

```sh
build/plugin/bin/Release/editorhost.app/Contents/MacOS/editorhost "build/plugin/VST3/Release/DAW Commit.vst3"
```

## The installers

- **Mac:** `installer/macos/build_pkg.sh` → `dist/DAW Commit <version>.pkg` (set `SIGN_IDENTITY` to sign it).
- **Windows:** `iscc /DAppVersion=<version> installer\windows\dcm.iss` → `dist\DAW Commit Setup.exe` (Inno Setup 6).

The version is written in one place, `__version__` in `src/dawcommit/__init__.py`; pyproject, CMake and both installers read it from there. CI builds both installers on every push (`.github/workflows/installers.yml`).
