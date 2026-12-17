+++
date = "2026-12-04"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 4, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The fourth of December let a visor host CX programs as apps, and let the wasm desk install programs and keep them across deploys. A visor can serve a model key to whitelisted visors, so a browser desk can talk to a model without holding a key. The CX agents were rebuilt on the new object model.

### Skywire: CX and Agents

**`6494`** runs CX programs as visor apps. An in process launcher app named `cx` runs its arguments and stops through the app's context, and an app entry whose binary is `cx` works with `visor app add`, `start`, `stop`, `restart`, `log` and the hypervisor apps page with no new commands. A program that listens on loopback is exposed with `serve add` and a key whitelist. It was tested with a looping program on the VM and a served program reached by a whitelisted key and refused for another, and not against a live visor.

**`6501`** lets a serve entry hold a model key for other visors, with `skywire cli serve add <port> --model-key-file <path> --whitelist <pks>`. It answers only the message request from the listed visors and forwards it to the model API, so cx-agent in a browser desk can use a model without the browser holding a key. It also fixes `serve --inject-pk` on the skynet path.

### Skywire: Wasm Desk

**`6473`** installs wasm programs in the desk shell, **`6475`** keeps installed programs across deploys and mounts them, **`6476`** installs from the desk's own site without the proxy, and **`6498`** lets `install -d` keep a program on a disk such as a pty fs mount. **`6478`** takes a websh version so that `which` finds installed programs, **`6495`** tells programs whether their stdin is piped, **`6497`** writes command output off the JS callback, and **`6500`** keeps the terminal following a burst of output. **`6485`** passes the tour flag in place of the boot options.

### Skywire: Interface

**`6480`** ports the VPN client pages from Angular to the new interface and **`6481`** serves the built in wallet at `wallet/pages/`. **`6477`** and **`6479`** embed the fonts, icon and translations with ui2. **`6474`** moves the home tabs after Local Visor into a More menu and **`6484`** removes an app entry from the apps list. **`6487`** and **`6488`** show every public key whole and translate runtime messages.

### Skywire: Skynet and Pty

**`6483`** reads only the handshake reply in skynet. **`6490`** tells the user to pick a port of 1024 or above when a low port is refused, and **`6486`** lets a serve entry win over the hidden pty service on its port. **`6493`** edits the pty whitelist live, from the CLI and the interface, and **`6499`** keeps pty fs mounts across restarts. **`6489`** removes a fake skynet networker after its test and **`6502`** fixes the descriptor, zh base and Windows ptyfs test failures on develop.

**`6496`** corrects 17 more visor IPs that the GeoLite2 data places wrongly, and **`6491`** groups the release notes by target.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#747`** and **`skycoin-cx#749`** to **`skycoin-cx#751`** carry the naming standard through the t2 to t5 names. **`skycoin-cx#752`** runs a program in process with `cx.ProgramRun`, and **`skycoin-cx#755`** stops it and runs several at once. **`skycoin-cx#748`** builds the tests with `nocxos` and `noregexp`, **`skycoin-cx#757`** deletes an unused record, and **`skycoin-cx#760`** refreshes the code count table and dependency graph in the README.

skycoin-cx-agents rebuilt the agents on one object model. **`skycoin-cx-agents#22`**, **`skycoin-cx-agents#26`** and **`skycoin-cx-agents#37`** (with **`skycoin-cx-agents#31`** for mimiclaw) hold every object in a manager named by a Gid, tick systems, and keep JSON only at the HTTP call. **`skycoin-cx-agents#25`**, **`skycoin-cx-agents#28`**, **`skycoin-cx-agents#30`** and **`skycoin-cx-agents#33`** tier the project folders and name files by system. **`skycoin-cx-agents#8`**, **`skycoin-cx-agents#10`** and **`skycoin-cx-agents#21`** add an in process turn runner for the agent server and stop it with the run's stop context. **`skycoin-cx-agents#36`** and **`skycoin-cx-agents#38`** run cx-agent in the Skywire wasm visor desk. **`skycoin-cx-agents#32`** and **`skycoin-cx-agents#34`** add a user guide and fix its bugs. **`skycoin-cx-agents#6`**, **`skycoin-cx-agents#7`**, **`skycoin-cx-agents#9`**, **`skycoin-cx-agents#11`** and **`skycoin-cx-agents#13`** apply the naming standard and state that each port is self contained.
