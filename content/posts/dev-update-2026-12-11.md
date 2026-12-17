+++
date = "2026-12-11"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 11, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The eleventh of December released [Skywire v1.3.118](https://github.com/skycoin/skywire/releases/tag/v1.3.118) and took the post-quantum identity binding out again. The CX chain moved out of skycoin-cx into its own repository, cx-chain, and skycoin-cx gained a base library module with a file system driver.

### Skywire

**`6577`** adds the v1.3.118 changelog and **`6576`** updates the Go modules.

**`6574`** was the third version of the post-quantum binding, with a recovery key from SLH-DSA-SHA2-192s and an automatic rebind. The same day **`6575`** removed the whole binding. No handshake uses the bound keys before the next phase, so it protected nothing yet. It grew every dmsg discovery entry from 178 bytes to 9,206 bytes, resent on every update, with a second copy in redis with no expiry. The fixes that came with it stay. The fallback discovery client reads the visor's own entry from the live discovery, so entry updates are no longer refused as out of sequence. `config gen -r` and `config update` keep config keys they do not know, and `config update` no longer logs `sk`. Operators do not need to do anything, and a `pq_seeds` block in a config is kept and ignored. The design document now says why Phase 1 was removed.

### CX

skycoin-cx is the modernized CX language. **`skycoin-cx#861`** moves the chain out of it into [cx-chain](https://github.com/skycoin/cx-chain), with its history. cx-chain runs a CX program as the state of a signed, replayable chain and imports cx, and cx imports nothing of it. The core keeps generic hooks instead of chain names, and the renamed hooks are listed under Needs action in its changelog. cx-chain builds as its own module and requires skycoin-cx, which has no chain.

**`skycoin-cx#852`** and **`skycoin-cx#853`** add the base library module `t0-cx-library-driver` with the file system driver. **`skycoin-cx#857`** and **`skycoin-cx#858`** add the FileLog redo and undo library with tree differences. **`skycoin-cx#855`** lets the host of `ProgramRun` give the file system, **`skycoin-cx#856`** adds cxos, the CX process server, and **`skycoin-cx#859`** serves its task API under `/tasks`. **`skycoin-cx#860`** adds the structure rules and a naming skill. **`skycoin-cx#854`**, **`skycoin-cx#862`** and **`skycoin-cx#863`** follow the driver split, and **`skycoin-cx#864`** moves to Go 1.27.5.

**`skycoin-cx-agents#96`** to **`skycoin-cx-agents#98`** move the file log into the driver library and pin the new cx.
