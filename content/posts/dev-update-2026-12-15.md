+++
date = "2026-12-15"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 15, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The fifteenth of December released three Skywire versions, [v1.3.121](https://github.com/skycoin/skywire/releases/tag/v1.3.121), [v1.3.122](https://github.com/skycoin/skywire/releases/tag/v1.3.122) and [v1.3.123](https://github.com/skycoin/skywire/releases/tag/v1.3.123). Skychat now has one chat page, the same in the hypervisor and in the skychat app. A skynet forward falls back to dmsg when no skynet route comes up, and contacts became names that resolve. A new bench lets language models write CX games.

### Skywire: Releases

**`6626`**, **`6633`** and **`6637`** add the changelogs for v1.3.121, v1.3.122 and v1.3.123. **`6634`** saves every live config change that autoconfig would undo. Many settings had the same gap as the transport port of **`6628`**, since a value changed on a running visor was undone by the next autoconfig. The ports, hypervisor addresses, dmsg server, routing and pty settings, stun servers and app autostarts now go into `skywire.conf`, and a test runs config generation once per variable to prove it. **`6629`** unregisters a run before `Run` returns.

### Skywire: Skychat

**`6639`** serves the same ui2 chat page from the skychat app that the hypervisor tab shows, at `/visors/<pk>/chat`, and **`6640`** removes the old standalone page. **`6638`** moves the chat handlers into their own package, and **`6645`** ports what only the old page had, such as file attach with drop and paste, channel kinds, the own address, a new contact form, export and import, and browser notifications. **`6617`** shows a standalone CXO group as one group in the web page. **`6642`** keeps history in memory when it is not persisted, and **`6644`** finds sent group files whose extension has capitals. **`6618`** and **`6641`** fix a descriptor tag and an integration test.

### Skywire: Skynet and Contacts

**`6649`** falls back to dmsg when no skynet route comes up. A skynet forward between two visors behind NAT failed in that case, and `skywire cli skynet start` now takes `--transport auto|skynet|dmsg`. The default, `auto`, races the skynet dial against five seconds and then uses dmsg, and stays on dmsg for a minute after a failure. `skynet srv` now serves its ports over dmsg too and enforces its whitelist on both paths.

**`6648`** makes a contact a name in the resolving proxies, SkyDNS and the wasm visor gateway. A contact named "My Home Server" opens at `http://my-home-server.dmsg:8096`, and a service stored on the contact, as in `skywire cli contacts set <name> --service jellyfin=8096`, makes `http://jellyfin.my-home-server.dmsg` reach that port. The names stay local and are never published. **`6646`** and **`6650`** show skynet forward legs in the route groups view, the visualizer and the status page's route tree, and **`6620`** times each visor's own connection for the visor list ping.

### Skywire: Pty Filesystem and Android

**`6619`** speeds up copying a file from an Android phone into a pty fs mount. It ran at about 7 KB/s because every few KB waited a full round trip. Writes are now buffered up to 1 MB and reads fetch a window that grows to 1 MB. **`6621`** and **`6631`** move a mount that fell back to dmsg, or a routed one, to the direct transport, and **`6630`** shows the transport before the key. **`6624`** accepts a bare name for a mount directory, **`6632`** times out a silent sftp peer and mounts Android storage for `/`.

**`6622`** runs the Linux build in Termux, **`6623`** limits its lookup tests to unix, and **`6625`**, **`6627`** and **`6635`** fix app tab, history, storage and input method issues in the Android app and run websh for a default pty session there.

### Skywire: Wasm Desk

**`6636`** lets the desk install packages from a manifest. A package keeps its tree in the browser program store, mounts it read only at `/usr/lib/NAME` and links its programs in `/usr/bin`. **`6643`** runs go builds in workers so the desk stays responsive during a cold build, and **`6647`** shows the desk loading as a boot log.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to 1.3.121, 1.3.122 and 1.3.123.

### CX Games

skycoin-cx-game-bench has language models write small CX games from short prompts, which are built, tested and played in the browser. **`skycoin-cx-game-bench#1`** adds the runner, the gallery and the reference games. **`skycoin-cx-game-bench#2`** makes the games desk packages and records the first runs. Of 8 prompts the builds and browser tests passed on 8 for claude-haiku-5-5, 7 for claude-sonnet-5-5 and 6 for qwen3.8-27b, and each failure was a reply slower than the 300 seconds the agent waits.

[skycoin-cx-games](https://github.com/skycoin/skycoin-cx-games) holds games written in CX, and its first playable version of a zombie survival game came on this day.

### CX

**`skycoin-cx#868`** draws cxfx on WebGL2 in the browser, so the OpenGL examples can run in the playground. It adds a WebGL implementation of the go-gl calls and a glfw layer that maps a canvas and its events. sys/gltext and sys/al are not in the browser build. **`skycoin-cx-playground#13`** moves the playground to it, and **`skycoin-cx-playground#15`** adds DEEPLINE, a desktop written in CX and drawn on WebGL2, with a window manager, a console, a file browser and a system monitor. **`skycoin-cx-playground#14`** runs the micro agent tests from the flat Android layout. **`skycoin-cx#869`** and **`skycoin-cx#870`** give each MCP type its own file and fix operands of an index's index. **`skycoin-cx-playground-android#91`** judges one tree with `-mode judge`.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#9`** by mrpalide is the fixing milestone. The first release was not what the owner asked for, since tuntap captures the traffic of a machine and does not tunnel between machines. The adapter now ends in the program on the same machine, and a CX program decides what happens to a connection, to accept, block, forward or process it. The tunnel between machines and the WireGuard modules are removed. The repository was renamed skycoin-cx-tuntap.
