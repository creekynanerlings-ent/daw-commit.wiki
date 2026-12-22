### The problem it solves

You've probably done this:

```
Midnight Drive.als
Midnight Drive v2.als
Midnight Drive v3 NEW BASS.als
Midnight Drive v3 NEW BASS (old drums).als
Midnight Drive FINAL.als
Midnight Drive FINAL final USE THIS.als
```

It works, until you can't remember which file had the good chorus, or which
one you sent to the singer. DAW Commit does the same job without the mess:
you keep **one** song, and it keeps the earlier versions for you, each with a
short note saying what you changed.

### How it works, in studio terms

Think of it like a studio notebook that also keeps a copy of the session
every time you write in it.

| In the studio | In DAW Commit |
|---|---|
| Writing "Day 3: new bass line, chorus at 124 BPM" in the session notebook | **Saving a version** with a note |
| Flipping back through the notebook | The **History** tab |
| Pulling out last Tuesday's session to hear it again | **Go to this version** |
| Doing a remix or a second take on a copy, so the keeper stays safe | A **branch** |
| Comping: taking the best bits of the second take back into the keeper | A **merge** |
| Putting something on the shelf to deal with later | **Parked** changes |

### What happens to your files

Nothing strange. Your song stays where it is, as a normal Live project you can
open without the plugin. DAW Commit adds one hidden folder, called `.r3v`,
inside your project folder, and keeps the versions there. Nothing is uploaded:
everything stays on your computer.

### Live's Save and a version are different things

This is the one idea worth getting right from the start:

- **Live's Save** (⌘S on a Mac, Ctrl+S on Windows) writes your song to disk,
  over the top of what was there. Keep doing it as often as you always do.
- **A version** is an extra snapshot you choose to keep, with a note. You can
  always go back to it, however many times you've pressed Save since.

The plugin only sees what Live has saved. So the order is always:
**Save in Live first, then save a version.**

[Contents](User-Guide) · [Words you'll see](Words-youll-see) →

---

*This page is part of the [User Guide](User-Guide). It's copied from [docs/user-guide.md](https://github.com/creekynanerlings-ent/daw-commit/blob/main/docs/user-guide.md) in the repo: change it there.*
