+++
date = "2026-11-28"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 28, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty eighth of November was a Skychat day, with calls, groups, a Telegram bridge and a chat tab laid out like Telegram Web in the new interface. Release checksums are now signed, and skycoin-cx gained five new system libraries for building and running code at run time.

### Skywire: Release Signing and Rewards

The updaters trust `SHA256SUMS` and `checksums.txt` from the same GitHub release as the binaries, so anyone who could replace release assets could replace both. **`6350`** signs the checksum files. **`6351`** confirms a transport by the peer's report, where requiring both edges to report it left out 32 visors that were online at least 75 percent of the day on 11-27.

### Skywire: Skychat

**`6352`** answers busy to a call while already on one, where a second call rang and answering made a three way call. **`6353`** stops calls from callers a visor has not accepted from ringing when message approval is on, since a stranger's message waited under Requests but their call rang straight through.

**`6354`** adds `skywire cli skychat bridge telegram`, which relays one skychat group to one Telegram chat and back, and **`6358`** adds `skywire cli skychat channel`, an MCP stdio server that pushes new group messages and DMs into a Claude Code session. **`6359`** adds `--via hv://<pk>` to run any CLI command on a visor attached to the local hypervisor or one of its sub-hypervisors, and **`6362`** makes `skychat group listen` and `events` follow the `--via` visor, where they had silently listened to the local one. **`6361`** forgets groups a visor left or deleted and adds deleting chats.

In the new interface, **`6355`** lays out the chat tab like Telegram Web with the network choice, delivery ticks, read receipts and the deleted message notice. **`6357`** adds replies in rooms and muting of notifications, **`6360`** keeps the thread still across polls, **`6363`** brings the file, forward and delete actions of the skychat page, **`6364`** names room senders and shows this visor's admin role, and **`6365`** sets the display name and picture from the interface and the CLI. **`6356`** and **`6366`** fix test failures on develop after the chat changes.

### Skycoin

**`skycoin#3348`** replicates four dependency bumps and rebuilds the explorer and web wallet bundles.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#626`** to **`skycoin-cx#629`** and **`skycoin-cx#631`** add the system libraries `sys/reflect`, `sys/serialize`, `sys/meta`, `sys/cxir` and `sys/compiler`. They let a program read and build types, encode programs, read the image of the running program, build and run other images, and hand source text to the Go compiler of cx. Each is off unless enabled by `--enable`. **`skycoin-cx#630`** keeps the image core inside a microcontroller's memory after this.

For speed, **`skycoin-cx#614`** checks an array index against the length of its array, where `a[100]` of a `[100]i32` had written past it. After that, **`skycoin-cx#635`** keeps the VM loop under the inliner's size limit, since the VM and image runners had become 1.7 to 2.4 times slower on every benchmark row, and **`skycoin-cx#636`** relaxes the check for arm64 and 386. The LLVM target returns one result as a value (**`skycoin-cx#616`**), keeps arrays and globals out of the VM memory (**`skycoin-cx#617`**), checks call depth only in functions that reach recursion (**`skycoin-cx#625`**), and warns on recursive calls (**`skycoin-cx#624`**). **`skycoin-cx#615`** links wasm without a scheduler.

**`skycoin-cx#611`** reads program arguments and standard input on every run path, **`skycoin-cx#612`** adds batch, instant and thread output modes, and **`skycoin-cx#634`** lets a CX server on js/wasm listen on the page's virtual network. **`skycoin-cx#619`** to **`skycoin-cx#623`** remove the string handling left on the run path, **`skycoin-cx#633`** puts the Gid type tags in one table, and **`skycoin-cx#609`** and **`skycoin-cx#610`** document each optimization.

### CX Playground for Android

**`skycoin-cx-playground-android#61`** runs the micro agent tests against current skycoin-cx main.
