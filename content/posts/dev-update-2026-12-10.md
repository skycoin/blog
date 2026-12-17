+++
date = "2026-12-10"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 10, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The tenth of December fixed a visor staying cut off from its hypervisor for 41 hours. A peer's filesystem can be mounted over skynet and shown in the Android Files app, and CX programs run in a worker in the desk so a loop cannot freeze it. A design for post-quantum node identity was written and a first version landed.

### Skywire: Hypervisor Link

**`6557`** fixes a visor's link to its hypervisor staying down for 41 hours while both kept running. One RPC call that never returned kept the visor from redialing after the hypervisor closed the connection. The visor now redials as soon as the connection ends. After a hypervisor restart, its visors could take minutes to return because two backoffs added up, so the short backoff now applies for ten minutes after a served connection ends. `connected_hypervisor` in `visor state` now lists only hypervisors with a live connection.

**`6556`** lists each connected hypervisor once in the overview. **`6558`** fixes missing and negative visor pings in the hypervisor's visor list. The tracker setup used a context that the hypervisor cancelled at once, so the dial failed and backed off for five minutes, and an old pong could give the next ping a wrong timestamp.

### Skywire: Pty Filesystem

**`6560`** mounts a peer filesystem over skynet, with `pty fs mount --transport skynet` or `skynet://<pk>`, and `auto` tries skynet first and then dmsg. It also fixes reading a file right after renaming it, which gave an error for about a second. Only the dmsg path was tested live, and the skynet path itself was not. **`6573`** dials a saved mount's dmsg transport over dmsg, **`6564`** stops a crash at startup when a saved skynet mount dials, and **`6570`** registers the mount commands without a per platform init.

**`6568`** shows pty fs mounts in the Android Files app. An Android app cannot mount with FUSE, so a mount becomes a storage location of a documents provider instead. It was tested on an emulator and not on a real phone.

### Skywire: Post-quantum Identity

**`6563`**, **`6565`** and **`6566`** add a design for post-quantum node identity, with the prior art and its recommendations. **`6567`** is its first phase. Each visor gets ML-KEM-768 and ML-DSA-65 keys from its own seeds, and a binding signed by the visor's key is published as an optional field of the dmsg discovery entry. Addresses do not change and peers need nothing. **`6571`** makes the binding deterministic with seeds in the config and a rebind command.

### Skywire: Other

**`6561`** runs CX programs in a worker in the desk, so a long loop no longer freezes it. During a 34 second loop the shell answered 11 commands where the on thread run answered one. **`6559`** drops a group message the page already shows. **`6554`** and **`6553`** update the Go dependencies and Skycoin, **`6555`** rebuilds netview and raises the Android size budget, and **`6569`** moves xsync to its main branch to fix the TinyGo build.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#843`** to **`skycoin-cx#848`** and **`skycoin-cx#850`** put one type in each file in every tier, and **`skycoin-cx#843`** adds `check-file-types`. **`skycoin-cx#849`** adds the short forms Re and Un to the naming standard. **`skycoin-cx#835`**, **`skycoin-cx#837`** and **`skycoin-cx#839`** class the tests and name the last exceptions. **`skycoin-cx#840`** to **`skycoin-cx#842`** register the graphics constants from a table and rename them. **`skycoin-cx#836`** enforces the no copy view of StringView and **`skycoin-cx#845`** fixes a test module. **`skycoin-cx#834`**, **`skycoin-cx#838`** and **`skycoin-cx#851`** cache the TinyGo build and move it to the TinyGo fork's newer builds.

In skycoin-cx-agents, **`skycoin-cx-agents#91`** to **`skycoin-cx-agents#93`** add file operation redo and undo logs and split them into driver, re and un packages. **`skycoin-cx-agents#90`**, **`skycoin-cx-agents#94`** and **`skycoin-cx-agents#95`** build with the newer TinyGo and rebuild the web interface. skycoin-cx-sound and skycoin-cx-tcell only took dependency updates.
