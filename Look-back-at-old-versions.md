Open the **History** tab. It lists every version, newest at the top, with
your notes. **"you are here"** marks the version you're on.

![History: a list of versions with notes and dates, and a tree of colored lines on the left](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/history.png)

The colored lines on the left are a **tree** of your branches: each branch has
its own color (main is purple), a line splits off where a branch started, and
joins back in where it was merged. Click **This branch** at the top to see
only the versions that led to where you are; **All branches** shows them all.
Clicking a version that started a branch, or a merge, says so under its name
("Started *faster chorus* from … on main", "Merged *faster chorus* into
main").

Click a version to see what it changed, in music words (here, the Bass
track's volume went from 0 dB to −14 dB):

![A version clicked in History, with Go to this version, Back up this version and Undo this version highlighted](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/history-version.png)

Files you moved show as **moved** (*Samples/kick.wav → Stems/kick.wav*), not
as one deleted and one added. Click **History of this file** next to any file
to list every version that added, changed, moved or deleted it; click one of
those to jump to it. (The **History** button next to a file in **Changes**
does the same.)

![History of this file lists each version that added or changed Midnight Drive.als](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/history-file.png)

Then you can:

- **Back up this version…**: saves that version as a Live Set you can open
  any time, without touching your song. See
  [Back up a version](Back-up-a-version).
- **Go to this version**: turns your song back into that version. (Live
  closes and reopens the song for a moment; see
  [below](When-Live-closes-and-reopens-your-song).)
  - Changes you hadn't saved as a version aren't lost: they're put aside
    (**parked**) and come back when you return.
- **Back to latest** (in the amber bar at the top while you're on an older
  version), or **Go to latest** on the newest version in **History**: takes
  you back to the newest version.

### While you're on an older version

An amber bar at the top reminds you that you're listening to the past.

![The amber bar: You're on an older version of main, with Back to latest, Make this the latest and Start a branch from here](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/history-older-version.png)

Saving a version, merging, switching branches and undo wait while you're
here, because a new version always goes on top of the newest one. The bar
gives you three ways on:

- **Back to latest**: back to the newest version.
- **Make this the latest**: you liked it better back then. It saves the old
  version (with anything you changed since) as a new version on top of the
  newest one. The versions in between stay in History, so nothing is lost.
  Your song stays open in Live.
- **Start a branch from here**: type a name, and a new branch begins at that
  old version, where you can save and merge.

If you had unsaved changes when you went back, they wait under
**Parked changes** in the **Changes** tab. **Bring here** brings them into
where you are now; **Discard** throws them away.

![Parked changes in the Changes tab: On main, 1 file, with Bring here and Discard](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/parked-changes.png)

← [Save a version](Save-a-version) · [Contents](User-Guide) · [Back up a version](Back-up-a-version) →

---

*This page is part of the [User Guide](User-Guide). It's copied from [docs/user-guide.md](https://github.com/creekynanerlings-ent/daw-commit/blob/main/docs/user-guide.md) in the repo: change it there.*
