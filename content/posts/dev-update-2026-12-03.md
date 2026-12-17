+++
date = "2026-12-03"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 3, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The third of December shipped two Skywire releases, [v1.3.115](https://github.com/skycoin/skywire/releases/tag/v1.3.115) and [v1.3.116](https://github.com/skycoin/skywire/releases/tag/v1.3.116). The wasm desk can run in an ephemeral mode, a reload of the visor no longer leaves the old run holding its ports, and the CX projects renamed their names to the new naming standard.

### Skywire: Releases

**`6453`** adds the v1.3.115 changelog and **`6457`** adds the one for v1.3.116, with **`6460`** adding the two fixes that went into it. **`6452`** embeds the CX build cores in the release binaries. **`6458`** stops a treestore test from hanging and **`6459`** makes the Docker and CI scripts pass shellcheck 0.12.0.

### Skywire: Visor

**`6469`** ends the old run before a reload starts the next visor. The reload had closed the visor but left the run that started it blocked, so everything tied to that run kept its ports and the reloaded visor could not bind them. **`6465`** closes the uptime recorder before a reload starts the visor again. **`6463`** reads the ready byte in the hypervisor Skynet connect, since the reverse proxy form on the Skynet page always failed with an invalid character error. A user reported it from the phone app.

**`6467`** opens a remote visor's chat through its hypervisor, and **`6468`** labels a channel owner's posts with the channel's name.

### Skywire: Wasm Desk

**`6454`** adds an ephemeral mode to the desk, which is always on for shared origin hosts. The desk keeps its config, secret key included, in a browser database, and on a host such as itch.io where many pages share one origin, any page could read it. In the ephemeral mode no snapshot is read or written, so each load gets a new key. **`6464`** opens the tour on the first visit and hands off to the dashboard tour, **`6470`** gives it short and full paths with new steps, and **`6471`** runs the terminal's first command after its prompt. **`6456`** fixes a test for the new mode.

### Skywire: Android

**`6441`** fixes the autoconfig in the Android app, and **`6455`** gives the Android terminal a normal keyboard and fixes the autoconfig wording. **`6462`** scrolls the terminal with a vertical drag. **`6466`** and **`6472`** add Stop visor and Restart visor shortcuts to the terminal app's icon.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to 1.3.115 and 1.3.116.

### CX

skycoin-cx is the modernized CX language, with chain mode. It adopted a written naming standard with a source for each rule (**`skycoin-cx#742`**). **`skycoin-cx#744`** makes the naming check report Message and unqualified Value, Result, Object, Tool and Name, and **`skycoin-cx#743`**, **`skycoin-cx#745`** and **`skycoin-cx#746`** rename the names it reported and give the text a defined type. **`skycoin-cx#739`** removes the dead gomobile command. **`skycoin-cx#740`** sizes globals by struct types declared after them and **`skycoin-cx#741`** reads the fields of an index operand through a struct pointer.

skycoin-cx-agents holds the CX ports of the femtoclaw, mimiclaw and zclaw micro agents, with their tests, tools, coding benchmark and terminal interface. **`skycoin-cx-agents#3`** checks its Go names against the skycoin-cx naming standard, and **`skycoin-cx-agents#4`** and **`skycoin-cx-agents#5`** hold meaningful text in one field types and drop Message and bare Tool from names.
