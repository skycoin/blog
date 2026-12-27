+++
date = "2026-12-19"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 19, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The nineteenth of December released [v1.3.134](https://github.com/skycoin/skywire/releases/tag/v1.3.134) and Skywire Mobile 0.0.17. Skychat calls ring on every page and carry sound in the full Android app. In Skywire Mobile the findings of a security review are fixed, so people who use it should update. CX gained function values, and WebGL programs in CX run on the fast vm.

### Skywire: Skychat Calls and Keys

**`6724`** rings an incoming call on every page of the web interface, with Answer and Decline, a tone and a browser notification. Before, a call only showed in the chat it belonged to, so it rang unseen anywhere else.

The same change carries the call's sound through the page. In the full Android app the visor has no microphone or speaker of its own, so calls there were silent in both directions.

**`6721`** lists the contacts under the key field of a new message, where phone browsers had offered none. Typing filters them by name or key.

**`6722`** drops spaces and invisible characters from a pasted key, in every field that takes one. A bad key now says, in the language of the page, how many characters it has or which one is wrong. **`6723`** adds a missing code tag.

### Skywire: Skychat Rooms and Recording

**`6726`** brings back the level meter while a voice message is recorded, with the length so far. **`6727`** turns the Play button of the ringback tone into a Stop button while it plays.

**`6729`** lists every member of a room after typing @, with name and picture. The list had stopped at 8 and often showed bare keys, since it was drawn before the profiles had arrived.

**`6735`** lets the down button return to the reply after a click on its quote went to the older message, as asked for in the Skywire chat. **`6736`** stops the Telegram bridge from posting old messages again. After a restart it had received 39 messages up to three weeks old and relayed them a second time.

### Skywire: Skywire Mobile

**`6728`** by mrpalide fixes the findings of a security review of the app, and **`6733`** follows up on it.

**`6732`** adds a Pty access screen. It lists the keys that may open the phone's shell and app files, and a key can be added by pasting or by scanning a QR code, and removed again. With it a phone can be mounted from another visor again, which had stopped because the app dropped that part of the config at each start.

The Files app no longer freezes on large remote folders. A listing now runs in the background and appears when it is ready. Chats show Today, Yesterday or the date, and members of a public group can share its address.

**`6734`** pins the F-Droid build tool to a version that knows the current Gradle.

### Skywire: Mounts and Release

**`6730`** edits a saved pty fs mount in place, in the Terminal tab and with `skywire cli pty fs mounts edit <dir>`. Changing a folder had meant removing the mount and adding it again. **`6731`** fixes its test on Windows. **`6725`** adds the changelog for v1.3.134.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to version 1.3.134.

### CX

**`skycoin-cx#905`** adds function values. A function can be kept in a variable, a struct field or a slice, passed to another function and called from there. There are no closures. Go functions that take a function, such as `strings.Map` and `sort.Search`, can now be called with one written in CX.

**`skycoin-cx#900`** lets programs that use WebGL, the page or registered libraries run on the fast vm. One such call had kept the whole program on the old loop, where its busiest loops ran about ten times slower. Several of the ported games now run on the vm completely.

**`skycoin-cx#902`** adds what a program needs to compute on the graphics card, with float textures and ways to read the results back. **`skycoin-cx-playground#32`** tests it in a browser, and **`skycoin-cx-playground#30`** computes the chaosrack flows there. **`skycoin-cx-playground#31`** makes the browser tests stop every browser process they start.

**`skycoin-cx#903`** and **`skycoin-cx#906`** bind more of the Go standard library, among it hashes, checksums, compression and buffered reading and writing.

### CX Chains

**`skycoin-cx#904`** and **`cx-chain#4`** refuse a chain state with a damaged byte when it is loaded. Some such states had loaded and then stopped the program with an error. With every byte of six example states flipped in two ways, 114870 states in all, none does so any more.

**`cx-chain#3`** lists all chain examples in one place and replays each of them in CI. **`skycoin-cx#899`** and **`skycoin-cx#901`** make the examples of 2019 and 2020 run with cx-chain, and **`skycoin-cx-fiber#9`** builds cx-fiber on it. **`cx-chain#1`**, **`cx-chain#2`**, **`cx-chain#5`** and **`skycoin-cx-fiber#8`** are upkeep.

### Skycoin

**`skycoin#3395`** reads `data_directory` from `fiber.toml`, which had been ignored without a message, and **`skycoin#3396`** fixes its test on Windows. **`skycoin#3393`** corrects the guides for making a new coin after running through them, and **`skycoin#3394`** fixes a format check.
