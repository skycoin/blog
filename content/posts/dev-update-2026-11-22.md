+++
date = "2026-11-22"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 22, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty second of November went to the Skywire reward server's memory, a set of naming and structure checks for the Go repositories, and a large run of CX language fixes.

### Skywire

A reward paid to the next index of an account xpub stayed out of the wallet until a manual scan. **`6291`** updates Skycoin so wallets scan ahead for new reward addresses, and **`6298`** and **`6299`** to **`6301`** cut the memory of the reward server. The geoip database is read through the shared mapped reader instead of being inflated onto the heap, which cost 59 MB in a heap profile of `rewards serve`. The reward server no longer holds the transport metrics feed, which filled to 465 MB, and keeps a digest of it. Version history is counted with a bitset per day, not a map keyed by date and key, and bandwidth collection decodes the 48 MB body one transport at a time. **`6296`** serves pprof to the survey whitelist so the reward server can be profiled where it runs.

**`6292`** lets a fatal exit from any unrelated visor goroutine end the process while the embedded reward cycle runs, so systemd restarts a visor that would otherwise be half dead. **`6303`** keeps `RPC_ADDR` off the process environment, where setting it changed it for everything else in the visor, and **`6294`**, **`6302`** and **`6304`** repair tests on macOS and Windows.

**`6293`** adds a naming section to `AGENTS.md`, **`6295`** adds `make check-names`, `make check-ifaces` and `make check-inits` to enforce it, and **`6297`** says how to back a speed claim, after the linker moved a CX benchmark by up to 41 percent with no code change.

### Skycoin

**`skycoin#3331`** scans bip44 and xpub wallets ahead on every block, so the web wallet and the CLI find a reward paid to the next index without a manual scan. **`skycoin#3332`** lets the web wallet scan local wallets when run with `--wallet-dir`, where the scan call went to a remote node that answered 403. **`skycoin#3333`** to **`skycoin#3336`** bring in the naming rules, the three guards and the speed claim rule from Skywire.

### CX

**`skycoin-cx#453`** short circuits `&&` and `||`, which had evaluated both operands. **`skycoin-cx#454`** adds `AGENTS.md` with the naming rule, and **`skycoin-cx#470`** adds long benchmarks in CX, C, Python and Bash with an operation counter.

A long run of fixes made invalid programs compile errors and wrong programs right. Literals and values: **`skycoin-cx#455`**, **`skycoin-cx#456`**, **`skycoin-cx#459`**, **`skycoin-cx#461`**, **`skycoin-cx#473`** and **`skycoin-cx#480`** cover slice, array and struct literals, type confusion, array declarators and results. Calls and operators: **`skycoin-cx#457`**, **`skycoin-cx#458`**, **`skycoin-cx#468`** and **`skycoin-cx#471`**, the last giving binary operators Go's precedence. Pointers and memory: **`skycoin-cx#462`**, **`skycoin-cx#463`**, **`skycoin-cx#464`** and **`skycoin-cx#469`**. Escaping locals now move to the heap, where a pointer to a local that outlived its function pointed into a dead frame, and the GC walks roots by a type descriptor. **`skycoin-cx#465`** makes a serialized program run again after it is read back.

Compile errors are now reported once each, in file and line order, as `file:line:column`, and the compiler goes on after recoverable ones. This is **`skycoin-cx#474`** to **`skycoin-cx#477`**, with **`skycoin-cx#478`** and **`skycoin-cx#479`** fixing nested imports and one line forms. **`skycoin-cx#460`** fixes `read()` on piped input and other small items from the old issue list. **`skycoin-cx#466`**, **`skycoin-cx#467`** and **`skycoin-cx#472`** steady tests that failed at random or on Windows.
