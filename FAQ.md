# FAQ

### Does DAW Commit change how my song sounds?
No. Audio passes through the plug-in untouched. It's on a track only so Live keeps it with your song.

### Where are my versions kept?
In a hidden folder called **.r3v** inside your project folder. Back up or move the whole project folder as usual and your versions go with it. Don't delete the `.r3v` folder: that deletes all your versions. See [Where are my versions kept?](Problems-and-fixes#where-are-my-versions-kept)

### Is anything uploaded? Do I need the internet?
No. Everything stays on your computer. The plug-in talks only to its own engine, running on your computer.

### Do I still need to press Save in Live?
Yes. Live's Save writes your song to disk; a version is an extra snapshot you choose to keep. The plug-in only sees what Live has saved, so **save in Live first, then save a version**. See [Live's Save and a version are different things](New-to-this-Start-here#lives-save-and-a-version-are-different-things).

### Does it work on my Mac?
Yes, on Apple Silicon (M1 or later) and Intel Macs, with macOS 11 or later. It's the same installer for both: it picks the right engine for your Mac. Before 0.2.0 it worked on Apple Silicon only.

### Which Live do I need?
Ableton Live 12 (Intro, Standard or Suite). Live 11 should also work. See [What you need](What-you-need).

### Can I open my song without the plug-in?
Yes. Your song stays a normal Live project. The plug-in only adds the `.r3v` folder.

### Can I share a project with my band or a collaborator?
Not yet: versions and branches stay on your computer. Sharing projects with a team is the next big step.

### Are my samples kept too?
Yes. Samples in the project folder are kept with each version. Samples from elsewhere on your computer are kept with the version as well, so going back brings them back. Samples from Live's own packs aren't copied: every computer with Live has its packs.

### Why does my computer warn me about the installer?
The installers aren't signed yet. On a Mac, use **Open Anyway** in System Settings → Privacy & Security; on Windows, **More info** → **Run anyway**. See [Install on a Mac](Install-on-a-Mac) and [Install on Windows](Install-on-Windows).

### Does it work with R3V?
Yes: DAW Commit reads and writes the same `.r3v` folder as R3V. See [R3V Compatibility](R3V-Compatibility).

### How do I remove it?
See [Remove DAW Commit](Remove-DAW-Commit). Removing the plug-in doesn't delete your versions.
