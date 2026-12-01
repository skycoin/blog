+++
date = "2026-11-24"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 24, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty fourth of November had the Skycoin 0.28.8 release, a fix for the reward server's transport graph, a batched network library for CX, and a program distribution system for the Android playground that went from a design to a working loader in one day.

### Skywire

**`6308`** moves Skywire to the Skycoin v0.28.8 release, after **`6307`** took in a fix that shows the wallet's CSRF notice only when the wallet API is on. **`6309`** serves the Go WebGL assets of the transport graph from the reward server, where the default graph view failed with a 404.

### Skycoin

**`skycoin#3337`** shows the ui2 CSRF warning only when the wallet API is on. The wallet at node.skycoin.com has both off and keeps its wallets in the browser, so the warning was false. **`skycoin#3338`** reloads an open wallet tab onto a new build, where pages, scripts and the cipher wasm had stayed old until a manual reload. **`skycoin#3339`** updates dependencies, and **`skycoin#3340`** and **`skycoin#3341`** write the 0.28.8 changelog.

### CX

**`skycoin-cx#523`** replaces the blocking `sys/tcp` with `sys/net`, a batched design where one goroutine per socket reads into a fixed ring and the program takes a batch of arrivals at each update. **`skycoin-cx#524`** records every batch with its clock reading so a network program can be replayed. **`skycoin-cx#513`** adds an execution record for every test program, with hashes of the serialized program, the source, the input and the output, and **`skycoin-cx#517`** fixes three bugs those records found. **`skycoin-cx#520`** adds the `sys/cipher` system library, linked only when imported and enabled.

The run path stopped allocating. **`skycoin-cx#504`** to **`skycoin-cx#506`** code each string operation on the old loop's path, move the str opcodes to views of program memory and remove Go allocation while it runs. **`skycoin-cx#527`** to **`skycoin-cx#530`** print values, run callbacks, print names and parse floats without making strings. **`skycoin-cx#511`** names windows, fonts and gifs by integer handles and resolves callbacks at compile time. **`skycoin-cx#518`** removes JSON from the core and stores the package loader's data in the text form. **`skycoin-cx#522`** reports the compile errors of `*init` in the REPL. **`skycoin-cx#512`**, **`skycoin-cx#521`**, **`skycoin-cx#525`**, **`skycoin-cx#526`** and **`skycoin-cx#531`** fix tests that failed on the CI screen or on Windows.

### CX Playground for Android

The design of the previous day became code. **`skycoin-cx-playground-android#22`** adds the signed program manifest with 512 byte blocks, a Merkle hash and a secp256k1 signature, and **`skycoin-cx-playground-android#23`** fetches programs over UDP with every packet at most 1200 bytes. **`skycoin-cx-playground-android#26`** keeps fetched programs on disk and in memory, **`skycoin-cx-playground-android#27`** adds a loader screen that lists the server's programs by state, and **`skycoin-cx-playground-android#28`** embeds the app bundle as binary manifests. **`skycoin-cx-playground-android#25`** checks a program's libraries, network use, imports and opcodes without running it.

**`skycoin-cx-playground-android#30`**, **`skycoin-cx-playground-android#33`**, **`skycoin-cx-playground-android#36`**, **`skycoin-cx-playground-android#46`** and **`skycoin-cx-playground-android#47`** build a DHT prototype with thin, medium and super nodes, announce and request instead of flood, and peer exchange modeled on Bitcoin. **`skycoin-cx-playground-android#35`** adds short forms for small packet sizes and **`skycoin-cx-playground-android#45`** lets a flag choose the forms with no automatic switch. **`skycoin-cx-playground-android#51`** makes the manifest a signed text envelope, **`skycoin-cx-playground-android#49`** removes JSON from the core, and **`skycoin-cx-playground-android#52`** makes the loader a CX program that talks over `sys/net`. **`skycoin-cx-playground-android#29`**, **`skycoin-cx-playground-android#32`** and **`skycoin-cx-playground-android#48`** add a test result line and test programs for hashing, memory and storage, and **`skycoin-cx-playground-android#50`** moves the app network calls to batched updates. **`skycoin-cx-playground-android#21`** and **`skycoin-cx-playground-android#24`** split the design into layout parts and bump skycoin-cx.
