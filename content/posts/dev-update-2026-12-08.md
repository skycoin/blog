+++
date = "2026-12-08"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 8, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The eighth of December gave the chat tab video playback and saved avatars. skycoin-cx-tuntap got its allow and deny lists and a CX manager, skycoin-cx-tcell began binding a terminal library for CX programs, and skycoin-cx added a way for CX functions to come from Go modules outside the repository.

### Skywire

**`6523`** plays videos in the chat tab and fixes group history, **`6522`** shows saved avatars in the chat tab, and **`6524`** lists the most recent chat first. **`6520`** runs `pty start` through the visor RPC port. **`6525`** offers remove only for apps the operator added, **`6527`** loads the VPN page under the desk's path prefix, and **`6528`** updates websh so tab completion no longer freezes the desk terminal. **`6521`** bumps skycoin-cx-agents for its security fixes and the CX logo.

### skycoin-cx-tuntap

mrpalide added two more milestones. **`skycoin-cx-tuntap#4`** is M3, the allow and deny lists. A filter sits around the adapter, and the transport sees only what the lists let pass. It parses IPv4 and IPv6 with TCP, UDP and ICMP, drops what it cannot parse, lets the deny list win over the allow list, and swaps a whole rule set at once with no restart. **`skycoin-cx-tuntap#5`** is M4, the CX manager. It runs the CX core built for Windows from checked in release archives, and it manages the states, stop and restart of CX program instances.

### skycoin-cx-tcell

skycoin-cx-tcell binds tcell v3 for CX as the library `tcell`, so CX programs can draw a text interface. It began with a single commit that adds the binding.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#797`** registers CX functions from Go modules outside skycoin-cx, and **`skycoin-cx#783`** designs runtime modules that reload without losing state. **`skycoin-cx#796`** notes the planned hand written parser. **`skycoin-cx#792`** holds host paths in validated path types, and **`skycoin-cx#798`** limits paths to 255 bytes of printable ASCII.

The rest of the day was cleanup. **`skycoin-cx#781`** and **`skycoin-cx#784`** finish the renames on the allowlist, **`skycoin-cx#785`**, **`skycoin-cx#786`** and **`skycoin-cx#789`** name every Go file after what it declares, and **`skycoin-cx#788`** renames the allowlist to `naming-rule-exceptions.txt`. **`skycoin-cx#787`**, **`skycoin-cx#790`**, **`skycoin-cx#791`**, **`skycoin-cx#793`** and **`skycoin-cx#794`** delete results and functions that no caller uses.

In skycoin-cx-agents, **`skycoin-cx-agents#62`** confines image reads to spiffs and follows no provider redirect, **`skycoin-cx-agents#64`** and **`skycoin-cx-agents#65`** add a backend store token, refuse policies that are not enforced and set a default sandbox. **`skycoin-cx-agents#72`** adds an Engine tab showing where agents run and what they use, **`skycoin-cx-agents#69`** describes the host and browser execution modes, and **`skycoin-cx-agents#71`** tests cx-agent writing, running and changing a plugin. **`skycoin-cx-agents#82`** adds a CX Tetris with a module registry and a reload equivalence test, and **`skycoin-cx-agents#83`** adds `memorybench`, the peak memory of each agent. **`skycoin-cx-agents#74`** removes mimiclaw and the license files, with **`skycoin-cx-agents#78`** expecting three agents after that. **`skycoin-cx-agents#70`**, **`skycoin-cx-agents#75`**, **`skycoin-cx-agents#77`**, **`skycoin-cx-agents#80`** and **`skycoin-cx-agents#81`** are the logo, file name, TinyGo and rename follow ups.
