+++
date = "2026-12-01"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 1, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The first of December was a day of Skychat and proxy fixes. Group chats recover after a visor outage, a visor keeps a spare proxy exit ready, and a dead exit is replaced. In skycoin-cx, chain programs got their own file names and a terminal library for text screens.

### Skywire: Skychat

**`6412`** backfills group messages after a visor outage, and **`6414`** refills a feed whose store lost objects. **`6413`** pulls a picture posted to a group as it arrives, and **`6421`** waits for the group scan goroutine on stop. **`6411`** brings the pinned bar, pins and member permissions to the app page, and **`6417`** joins a group by address and adds a compose mode. **`6416`** stops the chat log redrawing under the reader, and **`6418`** shows Telegram senders in bridged groups and renders links. **`6419`** fixes the test failures on develop after these changes.

### Skywire: Proxy and VPN

**`6422`** replaces a dead proxy exit that the visor chose and reports a dead pin, and **`6423`** never saves the exit the visor chose by itself and drops stale browser pins. **`6436`** keeps a warm spare exit, **`6437`** counts a stall when the browser gives up first, and **`6425`** stops a browser visor's skysocks client before it rotates its exit. In the CLI, **`6424`** lists skysocks-client in proxy status by name and labels an automatic exit, and **`6433`** labels standby tunnels.

**`6426`** stops treating a VPN tunnel that takes the default route as a network move. **`6420`** routes the address resolver's sudph address around the VPN, and **`6410`** fixes the errcheck and Windows failures left by the sudph logging of **`6407`**. **`6427`** drops a constant from an integration test.

### Skywire: Other

**`6415`** never registers a dmsg server at an unspecified address. **`6432`** prints public keys in full in the human readable output of the CLI.

### Skycoin

**`skycoin#3353`** adds message codes to the market responses of skydex, and **`skycoin#3355`** formats the generated layout templates of the interface and the explorer.

### Packaging

The `skywire-update` script in the AUR package leaves the wasm module alone when its checksum does not match, and `skywire-autoupdate` 1.3.114-2 carries the fix.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#672`** compiles chain sources under their base names, **`skycoin-cx#673`** refuses floats in chain spec version 2, and **`skycoin-cx#682`** keeps LF line ends in chain log and calls files on Windows. **`skycoin-cx#678`** compiles CX programs in process for a host, and **`skycoin-cx#679`** adds the screen functions of a text interface. **`skycoin-cx#680`** and **`skycoin-cx#681`** fix the lint of both.

In the compiler, **`skycoin-cx#674`** compiles a compound assignment to a computed index and **`skycoin-cx#675`** ignores string literals in the first passes. **`skycoin-cx#676`** and **`skycoin-cx#677`** record issue 665 and the preliminary string programs with their output.

**`skywire-cx#9`** and **`skywire-cx#10`** use the language features skycoin-cx added since the dmsg port was written.

### CX Playground for Android

skycoin-cx-playground-android is the Android CX playground and micro agents. The coding benchmark gained feedback condition runs on claude-haiku-5-5 (**`skycoin-cx-playground-android#80`**), unit tests of the harness (**`skycoin-cx-playground-android#81`**), and 22 tasks with one per error type and negative controls (**`skycoin-cx-playground-android#82`**). **`skycoin-cx-playground-android#83`** and **`skycoin-cx-playground-android#84`** record the error type runs on claude-haiku-5-5, claude-sonnet-5-5, qwen3.8-27b and qwen3.6-27b.
