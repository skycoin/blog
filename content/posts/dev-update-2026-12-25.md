+++
date = "2026-12-25"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 25, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty fifth of December released [v1.3.138](https://github.com/skycoin/skywire/releases/tag/v1.3.138), [v1.3.139](https://github.com/skycoin/skywire/releases/tag/v1.3.139) and [v1.3.140](https://github.com/skycoin/skywire/releases/tag/v1.3.140). The visor page has a Files tab, `skywire cli rsync` copies only what changed, and Windows updates from the web interface.

### Skywire: Please Update

v1.3.139 and v1.3.140 have important security fixes, and everyone should update. Details follow in a later release. The changelog of v1.3.140 names a few changes that operators should read.

### Skywire: Files Tab

**`6796`** adds a Files tab to the visor page. It lists the files of the computer the visor runs on, with upload, download, new folder, rename and delete, and downloads a folder as a zip file.

It follows the same access rules as the terminal, so it also works with visors of earlier releases. An upload that is cut off leaves the existing file as it was. A visor that runs as root shows a warning and can work as another user instead.

### Skywire: Copying Files

**`6792`** lets `skywire cli scp` copy several files, wildcards and, with `-r`, whole folders in both directions. Small files are sent without waiting for each answer, so a folder of 152 files took 10 seconds on a slow path where it had taken over 50. **`6793`** and **`6827`** fix the result count under TinyGo and a slow test.

**`6795`** adds `skywire cli rsync`, which copies files and folders to or from a visor and sends only what changed. With `--delete` it removes what the source no longer has. Without a visor in the paths it is an ordinary rsync, on one machine, over ssh or with an rsync server. The visor on the other side needs this version too. **`6797`** and **`6807`** fix a test and the TinyGo builds after it.

### Skywire: Updates on Windows

**`6787`** offers a newer release in the Info tab of a visor installed on Windows. One button downloads the installer, checks it against the signed checksums, installs it and starts Skywire again. Until now each installer had to be downloaded by hand.

**`6794`** names a newer release on Linux and macOS as well, with a link to its notes, and leaves the installation to the package manager. **`6828`** starts the apps again after an update with the button, which had left them stopped, and **`6826`** warns about stopped apps only after they had two minutes to start.

### Skywire: Terminal and Apps

**`6789`** keeps the Terminal tab above the on-screen keyboard of a phone, and **`6790`** makes the web terminal follow new output again after Enter. **`6791`** recognizes an older visor again, so commands fall back to what it can do instead of printing a raw error. **`6798`** fixes a restarted app that was stopped by the end of its own earlier run.

### Skywire: Transports

Much of the day went into finding faults that show only after long running or with a peer that stops answering. **`6812`** lets the transport manager close, where it had waited forever, and runs handshakes side by side, so a silent peer no longer holds up the others.

**`6816`** frees what a failed connection held. Every sudph dial had left something behind that later packets were checked against, so memory and work grew with each one. **`6817`** keeps the TCP port open when the stcpr transports are restarted, where no connection could come in until the visor restarted. **`6821`** closes a visor even when the address resolver never answers. **`6825`** and **`6829`** adjust tests.

### Skywire: Routing and dmsg

**`6813`** fixes a new stream over several routes that stalled when its first packet was lost, and keeps the data of a reader that pauses for longer than 30 seconds. **`6814`** keeps one slow peer from delaying the packets of the whole visor, **`6819`** passes control packets on unchanged through a relay, and **`6822`** fixes races between parallel dials.

**`6815`** no longer cuts a long upload or download over dmsg after a few minutes when all data goes in one direction. A copied file replaces the old one only when it is complete.

**`6820`** keeps dmsg servers and clients running through short faults, and **`6823`** makes a client that has just connected reachable through other servers after a second, not half a minute. The fixes from **`6820`** on went into v1.3.141 just after midnight.

### Skywire: Code Upkeep

**`6802`** removes 55 functions that nothing called and two dependencies. **`6801`** makes the checks fail on new comments longer than two lines, and **`6809`** shortens the old ones in two packages. **`6786`** stops a hanging CI job after an hour. **`6799`**, **`6800`**, **`6803`** and **`6824`** are small fixes, and **`6788`** and **`6818`** add the changelogs.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.138 and 1.3.140.
