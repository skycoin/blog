+++
date = "2026-12-12"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 12, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twelfth of December released [Skywire v1.3.119](https://github.com/skycoin/skywire/releases/tag/v1.3.119). A whitelisted key can now be limited to one folder or run as another user, and a VPN client works on a public visor with many transports. In skycoin-cx-tuntap, mrpalide finished milestone M6.

### Skywire: Releases and Fixes

**`6583`** adds the v1.3.119 changelog. **`6579`** fixes a VPN client that could not start on a public visor with 1683 transports, reported in the Skywire Telegram group. The client gets one variable per transport address, and a copy of all of them in one process variable passed the kernel's limit on the size of one string, so every exec from the visor failed. **`6589`** adds no direct route for an IPv6 address and **`6590`** removes the direct routes already added when one fails. **`6587`** changes the VPN server in every form of `--srv`.

**`6578`** bumps kcp-go so TinyGo can build linux/386. **`6597`** updates all Go modules and moves to webtransport-go v0.14, and **`6598`** rebuilds the netview module after it. **`6596`** rewrites the README in plain sentences and fixes stale claims.

### Skywire: Pty Access

A whitelisted key gets everything the visor's user has, a shell, exec and the whole filesystem, so a visor that runs as root gave every whitelisted key root's view of the machine. **`6591`** adds per key limits in `pty.key_access`. A key with a `root` gets that folder as `/` of its file mount, served so that `..` and symlinks cannot leave it, and its shell and exec are refused. Keys without an entry keep full access, and **`6592`** keeps the setting when a config is generated again.

**`6593`** lets an entry take a `user`. On a root visor, that key's shell, exec and file mount run with that user's id, groups and home, as with ssh, and **`6594`** adds `--remote-user` to ask the remote for a user. **`6595`** skips a test case on Windows names.

**`6584`** lets a local user open a saved pty fs mount, **`6585`** reports a link count of 1 for mounted files, and **`6586`** owns mounted files as the mounting user.

### Skywire: Interface

**`6582`** shows the dashboard tour in the page's language and **`6588`** scrolls a row's settings panel into view. **`6580`** bumps progterm for Android input fixes.

### Skycoin

**`skycoin#3390`** and **`skycoin#3391`** update the Go modules and two dependencies.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#7`** is M6 by mrpalide. It makes `tuntap` one program, where the first word decides whether it opens the window of the tray or runs a command, and `tuntap.exe` stays a program without a console on Windows. Part two sends all system traffic through the tunnel on Windows, with the review fixes for the CX manager and the tray window.

### CX

**`skycoin-cx#865`** and **`skycoin-cx#866`** serve the cxos tasks over the Model Context Protocol, also over HTTP, and **`skycoin-cx-agents#99`** and **`skycoin-cx-agents#100`** do the same for the agent server with `mcp -listen`. **`skycoin-cx#867`** returns declarations as byte slices.
