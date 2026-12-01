+++
date = "2026-11-27"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 27, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty seventh of November tightened the reward checks again and fixed a weak key in datagram routes. In skycoin-cx, the VM image ran all of its test records on a real ESP32-C6 board.

### Skywire

**`6349`** fixes the key of datagram routes. It was derived from the Noise handshake hash, which is computed from public handshake bytes only, so a relay visor on a multi hop route, or anyone who saw the handshake, could derive it and read or forge the route's datagrams. The key now comes from both transport keys, after the ML-KEM hybrid, salted with the handshake hash. It was tested with real handshakes but not between two live visors. Datagram routes between old and new visors drop datagrams until both are updated, and reliable routes are unaffected.

Rewards: **`6340`** counts only transports the other edge confirms, since a visor could meet the two transport requirement with transports it registered on its own, and **`6348`** turns the check on without the deprecated `--require-tp` flag. **`6341`** requires the signed IP from every survey of a version after v1.3.113 and not from a fixed date. **`6342`** checks the minimum version in the reward calculation, where visors below it were paid whenever they pushed a survey between prunes. **`6343`** tests recalculating a past day from the surveys on disk. **`6347`** starts the 1.3.114 changelog and **`6346`** bumps two CI actions.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#598`** adds `make flash-mcu` to build and flash an image to a board, and records the first run on real hardware. **`skycoin-cx#600`** records all 236 image records passing on the ESP32-C6, after the first run stopped at 196. **`skycoin-cx#599`** keeps the return jump inside a 32 bit int, where programs failed on TinyGo js/wasm, microcontrollers and 386.

**`skycoin-cx#602`** and **`skycoin-cx#603`** remove the remaining open error sites by reporting assert failures from integers and building runtime error text after the run. **`skycoin-cx#601`** adds Lua versions of the benchmark programs and **`skycoin-cx#605`** moves the Lua, Python and Bash ones to the cx-bench repository. **`skycoin-cx#604`** builds with `tinygo -no-debug` unless `--llvm-debug`, **`skycoin-cx#608`** passes clang the wasip1 triple for LLVM 22 and later, and **`skycoin-cx#606`** and **`skycoin-cx#607`** remove a false profile rate warning and fix the two CI failures that followed.
