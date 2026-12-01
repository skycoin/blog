+++
date = "2026-11-29"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 29, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty ninth of November opened a new repository, skywire-cx, which reimplements dmsg in CX and reached its first milestone in one day. skycoin-cx got chain mode, a CX chain checked by replay, and Skywire Mobile 0.0.14 fixes landed with more chat features for the new interface.

### skywire-cx

skywire-cx is dmsg reimplemented in CX. **`skywire-cx#1`** ports the Noise layer, the XK handshake over secp256k1 with ChaCha20-Poly1305, SHA-256 and the ML-KEM-768 hybrid, with its transport frames, and **`skywire-cx#2`** accepts frames out of order in a nonce window. **`skywire-cx#5`** adds the KK handshake that runs end to end inside a dmsg stream. **`skywire-cx#3`** ports the signed stream request and response, **`skywire-cx#4`** looks up entries and servers in dmsg discovery over HTTP, and **`skywire-cx#6`** ports the client side of yamux, the only multiplexer the servers use. **`skywire-cx#7`** dials a peer through a dmsg server, and **`skywire-cx#8`** reaches milestone 1. A Go dmsg client on a public dmsg server is reached by the CX client through that server over the internet, which passed through three public servers, and the CX code reads the public discovery over dmsg and lists its 9 servers. Both demos need the internet, so they are not part of `make check`.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#645`** adds `cx chain genesis`, which runs a program once and writes its state, and `cx chain apply`, which loads a state, calls a function in it and writes the next one. **`skycoin-cx#646`** runs every call in chain mode so a step gives the same state on every host, and **`skycoin-cx#647`** adds `cx chain publish` and `cx chain replay`, which sign one log entry per step and let a second node check it by replay. **`skycoin-cx#652`** caps the steps of a call and refuses recursion in chain mode.

A bad call must not crash every node that replays it, so **`skycoin-cx#648`** adds `make check-panic`, and **`skycoin-cx#649`**, **`skycoin-cx#651`** and **`skycoin-cx#653`** return runtime and compile errors instead of panicking. **`skycoin-cx#650`** checks the references of a deserialized program, where one damaged byte of a state had crashed `cx chain apply`.

**`skycoin-cx#643`** adds the Noise handshake primitives to the cipher library, which skywire-cx needs as host opcodes. **`skycoin-cx#639`** and **`skycoin-cx#640`** add directories, background commands and the environment, and **`skycoin-cx#641`** moves commands into the gated library `sys/osproc`. **`skycoin-cx#637`** accepts the lowest signed literals and **`skycoin-cx#638`** compiles a slice literal in a call inside a slice literal. **`skycoin-cx#642`** and **`skycoin-cx#644`** fix a Windows test and lint.

### CX Playground for Android

skycoin-cx-playground-android is the Android CX playground and micro agents. The micro agents moved to flat folders at the root (**`skycoin-cx-playground-android#62`**), parse JSON as strictly as the C original (**`skycoin-cx-playground-android#64`**), cut text where the C buffers end (**`skycoin-cx-playground-android#65`**) and write dates in one format (**`skycoin-cx-playground-android#66`**). **`skycoin-cx-playground-android#63`** lets the test stub send replies with any status and body to reach the error paths, **`skycoin-cx-playground-android#67`** adds a test script for each form of cx, and **`skycoin-cx-playground-android#68`** and **`skycoin-cx-playground-android#70`** move to the new file and process operations.

The coding benchmark has 25 tasks in five categories (**`skycoin-cx-playground-android#69`**) and records rounds, tokens and time per harness (**`skycoin-cx-playground-android#71`**). **`skycoin-cx-playground-android#72`** and **`skycoin-cx-playground-android#73`** cache the prompt and record claude-haiku-5-5 and claude-sonnet-5-5 on all 25 tasks with femtoclaw and mimiclaw, three runs per task and two needed to pass. Haiku solved 19 of 25 with both agents for $0.11, and Sonnet solved 20 with femtoclaw and 22 with mimiclaw for $1.89. Every unsolved task asks for a new CX program and the models wrote Go.

### Skywire: Skychat

**`6367`** and **`6368`** add @mentions of group members and member names in the member list, **`6370`** keeps pinned chats on the visor, and **`6371`** to **`6373`** give the chat tab one list with folders and pins, profile panels, keys and swipe, and a message menu with forward and multi select. **`6383`** opens a sender's profile from a group message. **`6385`** and **`6386`** let group admins delete any message for everyone. **`6382`** stores each group message once, where a replayed feed had shown a message several times. **`6380`** and **`6381`** stop the Telegram bridge relaying its own lines back and make it pick up new names sooner, and **`6384`** restarts the bridge with the visor. **`6376`** to **`6378`** say how to turn history on and let `visor app args` take a string starting with `--`.

### Skywire: Mobile

**`6374`** and **`6379`** are the fixes for Skywire Mobile 0.0.14, including a core crash under SkyVPN where bbolt panicked with `page 140 already freed`. **`6375`** fixes the F-Droid recipe, and **`6369`** repairs a chat test that failed in CI.
