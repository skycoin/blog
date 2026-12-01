+++
date = "2026-11-25"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 25, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty fifth of November was a memory day for the Skywire services, and a day when skycoin-cx gained a native target. `cx build --target=llvm` now writes LLVM IR and a native executable, and the system library functions became ordinary opcodes.

### Skywire

Most of the day went to the memory of the production transport discovery, found with heap profiles and redis key counts. **`6313`** keeps the previous bandwidth counters for 48 hours instead of 7 days, since they held about 814k keys and 188 MB of redis for about 150k live transports. **`6314`** keeps settled metrics leaves in redis for 2 days instead of 14, **`6315`** adds heartbeats to the online set only for today, and **`6317`** drops decoded archived days after 5 idle minutes. **`6318`** names the per-reporter fields of the daily bandwidth hashes by the key's DNS label, so they fit redis's compact hash encoding.

The same profile work reached other services. **`6316`** returns gzip bodies without spare capacity, where 106 MB sat in the growth of the routing shard bodies kept between publishes, and **`6321`** writes evicted object refcounts in one transaction. **`6311`** keeps `pkg/cmdutil` free of dmsg so that programs importing it no longer link it, and **`6312`** makes the help screen cloud a library other programs can import.

**`6319`** stops a late failed call back from crashing the visor with a nil pointer in the stream close, and **`6320`** dials new peer subscribers of a skychat group after releasing the lock, so one unreachable member no longer stalls the group for the whole dial timeout. **`6310`** adds the changelog for v1.3.113.

### CX

skycoin-cx is the modernized CX language, with chain mode. The LLVM target arrived in five steps. **`skycoin-cx#548`** adds side tables to the flat image, **`skycoin-cx#549`** writes textual LLVM IR with `cx build --target=llvm`, **`skycoin-cx#550`** gives scalar opcodes inline templates, **`skycoin-cx#551`** writes a native executable when clang is present, and **`skycoin-cx#552`** adds DWARF debug information. **`skycoin-cx#561`** updates the README to match.

Opcodes changed shape. **`skycoin-cx#533`** and **`skycoin-cx#534`** define every opcode in one static table and dispatch through a generated switch, with nothing registered at startup, and **`skycoin-cx#538`** does the same for library functions. **`skycoin-cx#553`**, **`skycoin-cx#555`** and **`skycoin-cx#556`** then make the cipher, net and file functions opcodes of their own, **`skycoin-cx#554`** lets `--enable` take a single library operation for sandboxing, and **`skycoin-cx#557`** removes the library call machinery nothing uses. **`skycoin-cx#540`** lets an embedding program add opcodes outside the table.

**`skycoin-cx#539`** makes BLAKE3 with a 256 bit output the hash of CX in place of SHA-256. **`skycoin-cx#535`** gives the heap a fixed cap allocated once at load, with `-heap-max` defaulting to the old maximum, and **`skycoin-cx#541`** reuses program memory across loads, since each load had cost about 85 MB. **`skycoin-cx#545`** adds the affordance literal and serialize selection, **`skycoin-cx#544`** adds `os.OpenReadWrite`, `os.Sync` and `os.Remove`, and **`skycoin-cx#546`**, **`skycoin-cx#547`** and **`skycoin-cx#536`** fix slice results of nested calls, `remove` into a different slice and the printing of stale locals. **`skycoin-cx#558`** to **`skycoin-cx#560`** move functions into a manager and name them by handle. **`skycoin-cx#562`** adds dependabot, scorecard and CodeQL, **`skycoin-cx#566`** publishes a GitHub release for a `v` tag, **`skycoin-cx#567`** names the `cx build` output after the source as `go build` does, and **`skycoin-cx#570`** and **`skycoin-cx#571`** check Go names in `make check` and rename the `t0-util` package.

### CX Playground for Android

**`skycoin-cx-playground-android#53`** moves every hash of blocks, files and manifests to BLAKE3, **`skycoin-cx-playground-android#54`** releases each program's memory so a load reuses it, and **`skycoin-cx-playground-android#55`** accepts a valid signature from any key and asks before running a program from an untrusted signer.
