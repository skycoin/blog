+++
date = "2026-12-27"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 27, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty seventh of December released [v1.3.144](https://github.com/skycoin/skywire/releases/tag/v1.3.144), [v1.3.145](https://github.com/skycoin/skywire/releases/tag/v1.3.145) and [v1.3.146](https://github.com/skycoin/skywire/releases/tag/v1.3.146). A visor's files can be a drive on Windows, the visor in a browser tab starts again, and CX OS got Skychat, a text editor and an agent.

### Skywire: Please Update

v1.3.144 has important security fixes, and everyone should update. Details follow later. Operators should read the notes at the top of each release, because a value written in `skywire.conf` now always wins, and uptime for rewards counts the time a visor was up.

### Skywire: Files as a Drive

**`6878`** shows the files of a visor as a drive on Windows. The command is `skywire cli pty fs mount <pk> X:`. On macOS the same command mounts them in a folder, which has not been tried on a Mac yet. `skywire cli pty fs webdav <pk>` serves the files to any WebDAV program. **`6903`** names the drive after the visor and warns in an administrator window, where File Explorer does not see it.

### Skywire: Windows

**`6900`** fixes the start of Skywire on a Chinese Windows. The start script had opened new windows without end. **`6902`** keeps the old config when one from the user's folder replaces it.

### Skywire: The Visor in a Browser Tab

**`6881`** makes the browser visor start again. Since v1.3.140 it had shut down a few seconds after its start. **`6889`** writes files in a tab faster, **`6890`** ends a freeze of a tab that runs a Worker, **`6880`** opens a new terminal tab without freezing the page, and **`6891`** queues WebTransport writes. **`6888`** lets the TinyGo build find WebSocket and WebTransport peers.

### Skywire: Connections

**`6893`** delivers data that was sent just before a connection closed. **`6898`** keeps a close that arrives while the route is still being set up, so the connection ends and does not hang. **`6896`** keeps a reply that comes after the input ended, in `skywire cli cat` and in forwarded ports.

**`6897`** opens a port mapped in the hypervisor UI only on the visor's own machine, unless "Share with the local network" is ticked.

### Skywire: Apps and Settings

**`6868`** makes apps start, stop and restart in every case, and an app told to stop stays stopped. **`6874`** separates the options of apps that run more than once and makes commands report a failure with exit code 1. **`6866`** and **`6895`** keep settings that were made before, on the command line and on a running visor. **`6871`** blocks IPv6 with the VPN killswitch on Linux and limits the size of app logs. **`6879`** stops Skychat without a panic.

**`6892`** and **`6894`** change defaults. `wisp serve` accepts websites only from its `--origin` list, `skywire doc serve` listens on the own machine, and the JSON lists of proxies and VPN servers hide those that are offline.

### Skywire: Skychat

**`6885`** loads the messages of a large group in minutes. It had taken about an hour.

### Skywire: Rewards and Deployment

**`6870`** counts uptime by the time of day a visor was up, so more reports do not raise it. **`6863`** and **`6864`** keep the feeds of the deployment services true to their store and calculate a missed reward day later.

### Skywire: Other

**`6865`** and **`6876`** shorten comments. **`6867`**, **`6869`**, **`6872`**, **`6875`**, **`6883`** and **`6899`** fix tests and small faults. **`6877`**, **`6882`** and **`6901`** add the changelogs.

### CX

skycoin-cx **`922`** sets the globals of a package after those of the packages it imports, as Go does. A global had got 0 when it read a value of a package with a later name.

skywire-cx **`17`** adds a Skychat client in CX. It sends direct messages to the Skychat of a normal visor and receives them, and it needs no visor of its own. For this dmsg-cx learned to accept streams and to register its key.

### CX Playground: CX OS

[CX OS](https://github.com/skycoin/skycoin-cx-playground) was one package and is now 16 packages in a fixed order, with **`59`**. **`57`** gives its names a clear subject, **`61`** puts all input in a queue so that drawing changes nothing, and **`66`** records and replays a session as a test. **`62`** allows more than one window of an app, and **`63`** keeps files after a reload.

**`60`** and **`70`** add a SKYCHAT window, which talks to other Skychat users from the browser. **`74`** adds a text editor.

### CX Playground: An Agent on the Desktop

**`71`** to **`73`** add an agent window to CX OS and CX Workstation, with skycoin-cx-agents **`108`**. The agent can open and move windows, read files, write a small CX program and run it. The page asks the user before the agent writes a file or runs a program. An example works without a key or a model.

CX Workstation was split into numbered packages with **`68`**, and **`69`** shows every error in one way.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.144, 1.3.145 and 1.3.146.
