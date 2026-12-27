+++
date = "2026-12-24"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 24, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty fourth of December released [v1.3.137](https://github.com/skycoin/skywire/releases/tag/v1.3.137). The `pty`, `scp` and `cat` commands take a name in place of a public key, and messages in groups with many offline members no longer arrive minutes late. tuntap runs on Android.

### Skywire: Names in Place of Keys

**`6778`** lets `skywire cli pty`, `skywire cli scp` and `skywire cli cat` take a name. It is looked up among the contacts and among the hostnames of the visors attached to the local hypervisor. A key always wins, and a name that fits several visors is refused with a list of their keys, so a command never reaches a guessed machine.

**`6780`** shows the web address made from a contact's name on the contacts page, such as `my-server.skynet`. When a contact gets no address, the page says why, for example that another contact has the name already.

### Skywire: Terminal

**`6782`** fits the web terminal to the part of a phone screen above the keyboard. The prompt and the row with Esc, Tab, Ctrl and the arrow keys had been covered. The title in the banner is stacked on a narrow screen.

**`6783`** sends the size of the terminal with `skywire cli pty start`, so long commands wrap in the right place in the full Android app. The command also stops reading keys when it ends, where it had taken the first key of the next command.

### Skywire: Skychat

**`6777`** reconnects to all silent members of a group at the same time. They had been tried one after another with 15 seconds for each, so a member who was online could wait behind every offline one.

**`6785`** makes the Call button under New message call the key typed there, where it had sent an empty key. **`6781`** refuses to pair a visor with its own key, which had left a request that waited for itself.

### Skywire: Other

**`6784`** opens connected remote ports again after a restart of the visor. These are the entries under Reverse Proxy in the web interface, which had been held only in memory. The remote side may come up later, since it is dialed when something connects.

**`6776`** sends the device id from the full Android app, as Skywire Mobile already does, because Android hides the network addresses that identify other machines. **`6779`** adds the changelog for v1.3.137.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to version 1.3.137.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#13`** by mrpalide is milestone M8, tuntap as an Android app. It captures the traffic of the phone, the allow and deny lists decide about it, and a CX program decides about the rest. Nothing goes to another machine.

The app shows the same pages as the desktop window, and the traffic list names the app that made each connection. A CX program can open no socket, write no file and start no program there. It was run on a phone with Android 16 and an emulator with Android 17. It has not been tried on Android 10, the oldest version it is made for.
