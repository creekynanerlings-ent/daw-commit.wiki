Liked the idea? **Merge** brings it into your main song.

1. Switch to the branch you want to bring the idea **into** (usually
   **main**).
2. In the **Branches** tab, click **Merge into main** next to your idea's
   branch.
3. It shows which versions come in. Click **Merge**.
   Changes from both branches are combined, even on the same track: one
   branch can change a track's volume, an effect's settings or a plugin while
   the other changes something else on that track.
   Changes you hadn't saved as a version are kept and combined too.
4. Only if **both** branches changed the **same setting** differently (the
   same volume, the same effect knob, or the same plugin) does it ask. Each
   such setting gets one row, grouped by track, with a button for each branch
   showing its value:

   ![Merge faster chorus into main: the Bass track's Mixer Volume is -14.0 dB on main and -6.0 dB on faster chorus](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/merge-dialog.png)

   Click the branch whose value you want. **Take everything from** at the top
   picks one branch for all of them at once. Everything else is combined
   either way.
   - If one branch **deleted** a track the other changed, you choose for the
     whole track, and there's a third button, **Keep both**: both versions of
     the track side by side, so you can choose by ear.

Live closes and reopens the song with the merged result, saved as a new
version. In History you can see the branch's line join back into main:

![History after the merge: the pink faster chorus line joins back into main at the merge version](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/merge-history.png)

> **Plugins:** a plugin keeps all its settings in one block, so two
> different changes to the *same* plugin (say, both branches turned knobs on
> the same Wider) count as one setting changed on both sides.

← [Try an idea without risking your song (branches)](Try-an-idea-without-risking-your-song-branches) · [Contents](User-Guide) · [When Live closes and reopens your song](When-Live-closes-and-reopens-your-song) →

---

*This page is part of the [User Guide](User-Guide). It's copied from [docs/user-guide.md](https://github.com/creekynanerlings-ent/daw-commit/blob/main/docs/user-guide.md) in the repo: change it there.*
