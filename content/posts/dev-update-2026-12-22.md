+++
date = "2026-12-22"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 22, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty second of December released [v1.3.135](https://github.com/skycoin/skywire/releases/tag/v1.3.135). Several CX programs can now run in one visor at the same time, and two visors can play Tetris against each other. The Skynet tab manages named websites, and the visor logs who visits forwarded ports. The terminal and sound libraries for CX have new homes, skycoin/cx-tcell and skycoin/cx-sound.

### Skywire: Named Sites and Visitors

**`6758`** lists the named sites on port 80 in the Skynet tab, each with its addresses, local service and whitelist, and can add, change and remove them. Changing the port 80 website in that tab used to remove them all, and they now stay.

**`6751`** opens a named site through a contact name, as in `http://blog.<contact>.skynet/`. It had shown the landing page when the contact was the visor itself, and through SkyDNS and the VPN for every contact.

**`6757`** writes visits to forwarded ports and sites to the visor's log. A website gives a line for each request, other ports a line for each connection when it ends, and a refused key gives one warning. Each port has a limit, so a busy one does not fill the log.

**`6756`** adds to the guide that Caddy must answer such a site over http, because it otherwise sends visitors to the internet address.

### Skywire: CX Apps in the Visor

**`6752`** runs several CX apps that use the network in one visor. A second one had waited until the first stopped. **`6760`** does the same for apps that use files. The guide for CX apps says which programs still run alone.

**`6761`** adds the app `cx-tetris`, a match between two visors. One is the host and the other the guest, and the match goes through a port forward, so each side names the other by its public key. A lost connection stops the match until it comes back. `skywire cli util nc` gets the flag `--raw`, which connects a terminal to the game's screen.

**`6762`** raises the size limit of the mobile library for a dependency this needed.

### Skywire: Shell, Groups and Termux

**`6753`** gives `skywire` inside `skywire sh` the variables of that shell, so that `SKYENV=my.conf skywire cli config gen -n` works there. Another tab or the visor in the same process does not see them. **`6754`** fixes a dependency check after it.

**`6750`** makes a chat group active again as soon as one member's messages arrive after a restart. With most members offline it had stayed pending although messages came in.

**`6763`** says in Termux why pty fs mounts and SkyDNS cannot work there. Android allows neither to an app without root, and the error now names what to use instead. **`6759`** fixes a race in reading the log, and **`6749`** adds the changelog.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to version 1.3.135.

### CX

**`skycoin-cx#908`**, **`skycoin-cx#909`** and **`skycoin-cx#910`** let several CX programs run in one process at the same time. Each has its own sockets, screen, input, open files and file log, and stopping one closes only what it opened. Before, an agent that waited for its model held up every other program.

**`skycoin-cx#912`** lets a library say that it keeps its state for each program. **`skycoin-cx#914`** runs programs that use reflection together with the heap, and all file functions, on the fast vm.

**`skycoin-cx#915`** fixes a crash in browser games with mouse look, where the second click had ended the program.

### CX Terminal and Sound Libraries

cx-tcell draws screens in a terminal and cx-sound is a small synthesizer. Both now live under the skycoin organization, and both give each program its own screen or sound, so that two programs that draw or play can run together.

**`skycoin-cx#913`**, **`skycoin-cx#916`**, **`skycoin-cx-agents#102`** and **`skycoin-cx-agents#106`** follow the module paths, which ended at `github.com/skycoin/cx-tcell` and `github.com/skycoin/cx-sound`.

### CX Agents

**`skycoin-cx-agents#107`** is the two player Tetris that Skywire runs. Both sides start from the same seed and send only their moves, so they hold the same boards and reach the same result. A match goes on when a lost connection returns within 60 seconds.

**`skycoin-cx-agents#105`** works around a fault in Node 24, which could hang after a program had already finished. About half of the CI runs had failed on it. **`skycoin-cx-agents#103`** and **`skycoin-cx-agents#104`** update the web interface and the versions, and **`skycoin-cx-playground#34`** generates the chaosrack models in the playground from the original source.
