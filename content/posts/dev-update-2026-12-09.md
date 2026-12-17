+++
date = "2026-12-09"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 9, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The ninth of December removed the Angular interfaces. The new interface, ui2, now serves the Skywire hypervisor, the Skycoin explorer and the Skycoin web wallet, and the Angular source and bundles are gone. skycoin-cx gained skycoin-cx-sound, a small synthesizer for CX programs, and a new benchmark repository.

### Skywire: Angular UI Removed

**`6538`** deletes the Angular hypervisor interface, its 12 MB embedded bundle and its CI job. The old `/angular/` address keeps working for one release and sends the page to the matching ui2 page. **`6532`**, **`6533`**, **`6535`** and **`6534`** point the desk windows, the CLI, the autoconfig and the reward guide at ui2, and **`6539`** removes the Angular scripts and updates the docs. **`6529`** and **`6531`** show the VPN tab for a visor in a browser tab, **`6530`** rewrites the dashboard tour for ui2, and **`6536`**, **`6537`** and **`6544`** fix translations and a chat height fallback for older browsers.

**`6543`** and **`6548`** bump Skycoin to drop the Angular explorer and take its branding option.

### Skywire: Visor

**`6540`** fixes a VPN client that failed with "network is unreachable" after the server connection succeeded. SetupTUN waits five seconds for NetworkManager after setting DNS, and if the tun lost its address in that time the gateway route was refused. The address is now assigned again right before the route is added. **`6549`** sends the visor's request and server logs to its own log output, where an in process visor such as the Gio window had printed them to the process's stdout, and stops a 30 second timeout from cutting the skychat proxy stream. **`6552`** lists LAN addresses in autoconfig only when the hypervisor interface listens on them.

**`6541`** and **`6542`** make `cli config` find the home config when no `-i` is given. **`6550`** and **`6551`** give the Gio shell window an icon, tab close buttons, a question before closing and the process's own output. **`6547`** bumps gio and progterm for Termux style keys in the Android app, and **`6546`** runs the dev visor in the Gio window when `./local/visor-window` exists. **`6545`** fixes two flaky tests.

### Skycoin

The explorer and the web wallet moved off Angular. **`skycoin#3374`** stops serving the Angular explorer and **`skycoin#3375`** deletes it, and **`skycoin#3376`** brings back `--files-folder` for branding. **`skycoin#3368`** and **`skycoin#3369`** serve `search.xml` and the favicon from ui2 and run the explorer end to end checks against it in Go. **`skycoin#3384`** and **`skycoin#3386`** stop serving and then remove the Angular wallet, and **`skycoin#3385`** ports its end to end specs to Go.

The web wallet gained the choice of node for each coin (**`skycoin#3378`**), bip44 accounts in browser wallets (**`skycoin#3379`**), the approximate dollar value of amounts (**`skycoin#3380`**) and a download of the addresses of a browser wallet from the backup page (**`skycoin#3381`**). **`skycoin#3377`** removes the buy page, **`skycoin#3382`** moves the cipher wasm registry out of skycoin-web, and **`skycoin#3383`** serves the favicon, icon, fonts and scripts from its own static files. **`skycoin#3366`** and **`skycoin#3367`** add the removal checklist, and **`skycoin#3370`** and **`skycoin#3373`** are a CI install and a golang.org/x/crypto bump.

### CX

skycoin-cx-sound is a small synthesizer for CX programs, the library `sound`, using Web Audio under js/wasm. It began with one commit. skycoin-cx-tcell lets the page paint after each screen show under js/wasm and opens the desk shell's terminal.

cx-bench holds cross language benchmarks, the same programs in CX, Go, C, Lua and Python, native and in wasm. **`cx-bench#12`** makes every form do the same work, since C, Go and TinyGo had read a volatile zero in every inner iteration while CX native read it once, and reruns all 16 forms. **`cx-bench#13`** draws the chart with larger text and **`cx-bench#14`** marks the November results superseded. **`skycoin-cx#801`** replaces the performance numbers in skycoin-cx with that run.

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#823`** gates the clock, random and graphics operations as libraries and **`skycoin-cx#826`** states that CX loads no external library. **`skycoin-cx#816`** grows managers by a quarter and reuses the lexer token, and **`skycoin-cx#824`** compiles REPL lines with the current grammar. **`skycoin-cx#807`**, **`skycoin-cx#808`**, **`skycoin-cx#810`** to **`skycoin-cx#812`**, **`skycoin-cx#814`**, **`skycoin-cx#818`** to **`skycoin-cx#821`** and **`skycoin-cx#825`** give paths and names their own types. **`skycoin-cx#813`**, **`skycoin-cx#815`**, **`skycoin-cx#827`**, **`skycoin-cx#828`**, **`skycoin-cx#830`** to **`skycoin-cx#833`** classify the tests, and **`skycoin-cx#799`**, **`skycoin-cx#800`**, **`skycoin-cx#802`**, **`skycoin-cx#806`**, **`skycoin-cx#817`** and **`skycoin-cx#829`** are fixes and upkeep.

In skycoin-cx-agents, **`skycoin-cx-agents#63`** by dtabar adds `cx-role`, a Go launcher, and a guide for running CX as the file editing agent inside a host controlled visual build loop. **`skycoin-cx-agents#84`** to **`skycoin-cx-agents#86`** play the CX Tetris on a tcell screen with sound, as `termanim tetris`. **`skycoin-cx-agents#87`**, **`skycoin-cx-agents#88`** and **`skycoin-cx-agents#89`** pin cx versions and record memorybench before and after.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#6`** is M5 by mrpalide. The owner decided on 2026-12-09 that the interface of version 1 is a desktop program and not pages in a browser, so the web interface built first is taken out again. What is left is a cap on the size of the log answers of the API, and the design of the desktop program is in `docs/design/M5-desktop-gui.md`.
