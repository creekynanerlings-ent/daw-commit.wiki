Want a copy of a version as a normal Live Set, to send to someone, play
live, or just keep? Click **Back up this version…** on a version in
**History**, or **Back up…** on a branch in **Branches** (for that branch's
newest version). DAW Commit asks which kind of backup you want:

![The Back up dialog: Just save the set, or Save and collect all, and Open it in Live afterwards](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/backup-dialog.png)

| | What you get | Where |
|---|---|---|
| **Just save the set** | One `.als` of that version. It uses your project's samples, so it's small. | Your project's **vc-backups** folder, named like *Song (main, 3f9c2a1b44, 2026-12-21).als* |
| **Save and collect all** | A whole project of its own with every sample copied in, like Live's **File → Collect All and Save**. Move it, share it, open it on another computer. | A new folder next to your project, like *Song (2026-12-21, 3f9c2a1b) Project* |

- **Save and collect all** says how much it copies first (for example
  "Copies 94 samples · about 3.7 GB"). A big copy takes a while, and into a
  folder Google Drive, Dropbox or iCloud syncs, all of it is uploaded too.
  It copies in the background: the dialog closes and a bar above the tabs
  shows how far it is. You can keep working, or even close the plugin's
  window: the bar is back when you open it again. **Stop** ends it and
  removes the half-made copy.
- Tick **Open it in Live afterwards** to open the backup straight away. Live
  closes the song you have open to do that; if it asks to save, choose
  **Save**.
- Your song and its versions don't change. The **vc-backups** folder is left
  out of versions, so backups never show up as changes.
- From the command line: `dcm backup <version or branch>`, or add
  `--collect` for a project with all its samples.

← [Look back at old versions](Look-back-at-old-versions) · [Contents](User-Guide) · [Take back one version (undo)](Take-back-one-version-undo) →

---

*This page is part of the [User Guide](User-Guide). It's copied from [docs/user-guide.md](https://github.com/creekynanerlings-ent/daw-commit/blob/main/docs/user-guide.md) in the repo: change it there.*
