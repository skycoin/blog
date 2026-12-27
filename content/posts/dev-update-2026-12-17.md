+++
date = "2026-12-17"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 17, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The seventeenth of December released four Skywire versions, from [v1.3.129](https://github.com/skycoin/skywire/releases/tag/v1.3.129) to [v1.3.132](https://github.com/skycoin/skywire/releases/tag/v1.3.132). Files copy several times faster to and from another visor over a slow link, and two phones can mount each other's files over skynet. A new repository holds games written in CX, and the playground can run them.

### Skywire: Pty Filesystem

**`6697`** lets a pty fs mount between two phones use skynet. The dial tried stcpr for 8 seconds and then sudph for 8 seconds, and a phone never accepts stcpr, so the time was spent before a route through other visors could start. It now tries both at once and leaves the rest of the time to the route. Between two test visors in separate NATed networks the dial had succeeded 0 of 6 times and now succeeds 6 of 6, in 11 to 15 seconds.

**`6698`** reads ahead in the full Android app, as the Linux mount already did. The app had fetched at most 1 MB per round trip, and it now keeps up to 8 MB requested ahead of the reader. A sequential read of 64 MB went from 16.1 to 97.9 MB/s at 60 ms and from 6.6 to 39.7 MB/s at 150 ms.

**`6701`** does the same for writes, on Linux and in the full Android app. Each write had waited for its answer before the next one was sent. Several are now in flight at once, and the end of the copy still waits for all of them and reports the first error. On the Linux mount a write went from 13.5 to 57.6 MB/s at 60 ms and from 6.1 to 30.2 MB/s at 150 ms.

**`6695`** fixes the lint of the mount code on Windows and macOS.

### Skywire: Uptime

**`6700`** makes `skywire cli ut` say so when a visor is not in the tracker list. An offline visor printed nothing, which read as if it had never been online.

**`6705`** and **`6706`** keep offline visors in the uptime summaries of the transport, service and dmsg discoveries. A visor that had sent no heartbeat today was left out together with its past seven days, though that data was still stored.

### Skywire: Android and Skychat

**`6703`** stops the terminal of the full Android app from losing a key typed right after Backspace, where "xyz" could arrive as "xz". The phone's keyboard was restarted after each erased letter, and a key typed during the restart was lost.

**`6694`** keeps the skychat profile popover inside the chat panel and lets it scroll, where the QR code had been cut off at the bottom.

### Skywire: Releases

**`6696`**, **`6699`**, **`6702`** and **`6704`** add the changelogs for v1.3.129 to v1.3.132. The first of them carries the battery work of the day before and a steadier adaptive routing preset.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.129 to 1.3.132.

### CX Games

skycoin-cx-games is a new repository for games written in CX. Most of them were written for the CX of 2021 and no longer compiled. **`skycoin-cx-games#1`** adds a tool that rewrites such source for the current compiler and lists what it cannot fix.

**`skycoin-cx-games#2`** ports contest-elim, **`skycoin-cx-games#5`** ports snake, **`skycoin-cx-games#6`** ports flappy-cat with a newly drawn cat, and **`skycoin-cx-games#9`** ports brick-breaker, which gained four rows of bricks, lives, a score and faster levels. **`skycoin-cx-games#3`** adds gem-vault, a maze chase on the engine of the old pacman with its own mazes and characters. **`skycoin-cx-games#7`** and **`skycoin-cx-games#8`** add dropstack, a falling block puzzle written new.

**`skycoin-cx-games#4`** adds a small pixel font that draws text in the browser, with a font demo.

**`skycoin-cx-playground#16`** gives the playground a Games section, where a game can have several source files and its own pictures. **`skycoin-cx-playground#17`** to **`skycoin-cx-playground#23`** add the games to it.

### CX

**`skycoin-cx#874`** fixes the size of a variable declared from a field, as in `x := s.f`. It was given the size of the whole struct, so every run copied all of it. With an array of 40000 numbers next to the field, 20000 reads took 260 ms, against 1 ms when the type was written out. `x := s.inner` for a struct field compiles now too.

**`skycoin-cx#875`** and **`skycoin-cx-agents#101`** follow new module paths of the terminal and sound libraries.
