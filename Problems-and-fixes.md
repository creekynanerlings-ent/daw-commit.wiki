### The plugin isn't in Live's list

1. In Live, open **Settings** (Mac: **Live** menu → **Settings…**;
   Windows: **Options** → **Settings…**).
2. Go to **Plug-Ins**.
3. Turn on **Use VST3 Plug-In System Folders**.
4. Click **Rescan**.

![Live's Settings, Plug-Ins page: Rescan Plug-Ins and Use VST3 Plug-In System Folders set to On](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/live-settings-plugins.png)

Still missing? Run the installer again, then quit and reopen Live.

### Windows: the plugin window says it needs WebView2

DAW Commit's window is shown by Microsoft Edge WebView2 Runtime, a free part
of Windows that most PCs already have. If yours doesn't, the window says so.
Click **Get WebView2 from Microsoft**, download and install the "Evergreen"
runtime, then close the plugin window and open it again. Your sound isn't
affected while it's missing: the plugin passes audio through as normal.

### The plugin shows "Starting DAW Commit again…"

It's restarting its background helper. Wait a few seconds. If it stays, close
the plugin window and open it again.

### A yellow bar says the song "is open in Live"

That's information, not an error. It's a reminder that switching, going back
or merging closes and reopens your song for a moment.

### Nothing shows up in Changes after I edited my song

Save in Live first (⌘S / Ctrl+S). The plugin only sees saved changes. It
updates within about 5 seconds, or click **Refresh**.

### Mac: it can't tell which song Live has open

Give Live permission to read window names: **System Settings** →
**Privacy & Security** → **Accessibility** → turn on **Ableton Live**.
Then quit and reopen Live.

### "Some plug-ins are disabled" in Live

That's about other plugins your song uses that aren't installed on this
computer, not about DAW Commit.

### Check the project: plugins, samples, which Live

Click **Project check** at the top of the plugin. It lists each song in the
project, the Live that saved it and the plugins it uses, and where your
samples are: in the project folder, elsewhere on your computer, or from Live
packs. Samples that are **missing** are listed first in red; in Live, use
**File → Manage Files** to find them. The check only reads; it changes
nothing.

![Project check: 1 sample missing in red, then the set, its plugins, and where the samples are](https://raw.githubusercontent.com/creekynanerlings-ent/daw-commit/main/docs/images/project-check.png)

### "needs R3V … or later"

The project's `.r3v.yaml` rules file was written for a newer R3V than this
DAW Commit understands. Update DAW Commit.

### Where are my versions kept?

In a hidden folder called **.r3v** inside your project folder. Back up or move
the whole project folder as usual and your versions go with it. Don't delete
the `.r3v` folder: that deletes all your versions.

← [Good habits](Good-habits) · [Contents](User-Guide) · [Remove DAW Commit](Remove-DAW-Commit) →

---

*This page is part of the [User Guide](User-Guide). It's copied from [docs/user-guide.md](https://github.com/creekynanerlings-ent/daw-commit/blob/main/docs/user-guide.md) in the repo: change it there.*
