# DAW Commit

**Version control for Ableton Live.** Save versions of your song with a note, go back to any of them, try ideas on branches without touching your main song, and merge the ones you keep, from a VST3 plug-in on your Main track. Mac and Windows.

![The DAW Commit plug-in window open in Ableton Live](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/live-plugin-window.png)

## For musicians

- **[User Guide](User-Guide)**: installing it, adding it to a song, saving versions, going back, branches and merging, in plain words with pictures. Start with [New to this? Start here](New-to-this-Start-here).
- **[FAQ](FAQ)**: quick answers (does it change my sound, where are my versions kept, can I share with my band).
- **Download**: the installers are on the [Releases](https://github.com/creekynanerlings-ent/daw-commit/releases) page.
- **Something wrong?** See [Problems and fixes](Problems-and-fixes), or [open an issue](https://github.com/creekynanerlings-ent/daw-commit/issues).

## For developers

DAW Commit is a Python port of [R3V](https://github.com/nonlabhq/r3v) that keeps R3V's on-disk format, with a Svelte web page and a C++ VST3 plug-in around it.

- [Architecture](Architecture): how the engine, the app page and the plug-in fit together, and where things are in the code.
- [Building from Source](Building-from-Source) · [Testing](Testing) · [Releasing](Releasing)
- [R3V Compatibility](R3V-Compatibility): what's the same as R3V, and what isn't yet.
- [Paying Down Tech Debt](Paying-Down-Tech-Debt)

*DAW Commit is an independent project and isn't made by or affiliated with Ableton. Licensed under Apache-2.0.*
