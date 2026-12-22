# Releasing

A release is a version number, notes in `CHANGELOG.md`, a tag `v<version>` on `main`, and a GitHub Release with the two installers.

## With Claude Code: `/release`

The repo has a Claude Code skill for this (`.claude/skills/release/SKILL.md`). Type `/release` and it:

1. checks `main` is clean, matches GitHub, and passed CI;
2. reads the commits since the last release and suggests the next version (while it's 0.x: minor for new features or a compatibility change, patch for fixes only);
3. on a `release/v<version>` branch, sets the version, writes the `CHANGELOG.md` notes (musicians first, then developers, always with install steps), updates the user guide's installer names, and runs the checks;
4. opens a release pull request and waits for CI;
5. after the merge, tags `main` and pushes the tag;
6. waits for the release workflow's draft release, then publishes it.

It asks before every step that changes GitHub: pushing, merging, tagging and publishing.

## What the tag does

Pushing `v<version>` runs `.github/workflows/release.yml`:

1. **check**: the tag must equal `__version__` in `src/dawcommit/__init__.py`, and `CHANGELOG.md` must have a `## <version> - <date>` section;
2. **build**: both installers, with the same `installers.yml` CI uses;
3. **draft**: a **draft** GitHub Release named "DAW Commit <version>", with the notes and `DAW Commit <version>.pkg` and `DAW Commit <version> Setup.exe`.

Nothing is public until the draft is published.

## By hand

1. Set `__version__` in `src/dawcommit/__init__.py`, the only place the version is written.
2. Add the version's section at the top of `CHANGELOG.md`. Check it with `uv run python scripts/release_notes.py <version>`.
3. Land that on `main` through a pull request.
4. `git tag -a v<version> -m "DAW Commit <version>" && git push origin v<version>`
5. When the release workflow finishes, check the draft on the Releases page and publish it.

The installers aren't signed yet, so the notes always tell people how to get past the Mac and Windows warnings.
