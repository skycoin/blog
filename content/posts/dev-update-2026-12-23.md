+++
date = "2026-12-23"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 23, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty third of December released [v1.3.136](https://github.com/skycoin/skywire/releases/tag/v1.3.136). Copying files between visors got its own commands, `skywire cli scp` and `skywire cli cat`, with progress and a direct path on the local network. An operator can now choose which dmsg servers a visor connects to. tuntap runs on macOS.

### Skywire: Copying Files

**`6772`** adds `skywire cli scp` and `skywire cli cat`. They had been under `skywire cli dmsg`, which said too little, since both use skynet first and dmsg second. The old names keep working. The same change adds the changelog for v1.3.136.

**`6765`** looks for the other device on the local network first and connects to it directly, as `pty` does. A copy between two devices on the same Wi-Fi could go through other visors or a dmsg server.

**`6769`** shows the percent, the speed and the time left, where a slow copy had looked stuck. **`6764`** makes Ctrl+C stop the copy. Before, the command ended but the visor went on until the whole file was sent. Both need the new version in the visor too, as it does the copying.

**`6775`** shows the progress in the terminal of the full Android app and in `skywire sh` as well, fitted to the width of a phone. With `-i`, the command asks before a download replaces a file.

### Skywire: Choosing the dmsg Servers

**`6768`** adds `DMSGSERVERS` to `skywire.conf`, the complete list of dmsg servers the visor connects to. Each such server sees the visor's IP address, and until now a visor took its servers from the discovery and opened more sessions to reach a peer. Peers on other servers are reached through the listed ones.

A visor with `ARTRANSPORTLIMIT=-1` and `NODIRECTTRANSPORTS=true` now also refuses direct transports from others, answers no WebRTC offers and asks no STUN server for its address.

The privacy guide has the steps for hosting a hidden service this way. **`6767`** corrects what the guide said about long rotating routes. They protect against an observer who sees part of the network, and the guide now says so, and what the route setup node knows.

### Skywire: CX Tetris

**`6770`** keeps the `cx-tetris` app running after Esc, which now ends the match and leaves the app waiting for the next one. **`6771`** makes `skywire cli util nc` work in the terminal of a browser visor, where it had always been refused, so the game can be played from a browser tab.

### Skywire: Dependencies

**`6773`** moves the Go dependencies to their latest versions, with quic-go 0.67 for the QUIC and WebTransport connections. **`6774`** keeps generated code that Skywire does not need out of the mobile library, which saves about 650 KB. **`6766`** fixes a test that failed at times on Windows.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to version 1.3.136.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#10`** by mrpalide is milestone M7. Everything tuntap does on Windows it now does on a Mac, the window included. It runs as a service that macOS starts, with the network lock in the firewall of the system and the CX programs under an account of their own. The window needs administrator rights and is started with `sudo tuntap`.

The last changes of the day add a guard. When the service ends for any reason, a second process puts the DNS settings back and ends the CX programs that are left. It also takes the network lock off, unless the kill switch is on.

**`skycoin-cx-tuntap#11`** closes the adapter before its owner is told that it is gone, which a test had seen the wrong way round in about 1 of 2500 runs. **`skycoin-cx-tuntap#12`** records the remaining runs, among them a restart of the Mac with the kill switch on, and all passed.

### CX

**`skycoin-cx#918`** lets CX programs read and write the network with byte slices, so received data can be passed on without a copy loop. A SOCKS5 proxy written in CX went from 0.2 to 78 MB/s, measured once on one machine.

**`skycoin-cx#920`** adds a setting for connections to peers that stop reading. One such peer had held up every other connection of the program. With `net.WriteWaitSet(handle, false)` a write returns at once instead, and the program is told when there is room again. A proxy can also pause the reads of a connection to slow down the faster side.
