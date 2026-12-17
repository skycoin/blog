+++
date = "2026-12-13"
tags = ["Development", "Skywire", "Skycoin"]
title = "Skywire Development Update — December 13, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The thirteenth of December released [Skywire v1.3.120](https://github.com/skycoin/skywire/releases/tag/v1.3.120), which fixes a startup crash of v1.3.119 on 32 bit ARM. CI now runs the whole tree as 386 on every push. Skychat gained a fetch button for files that are missing and stored room history on a phone.

### Skywire: Release

**`6603`** fixes the crash. v1.3.119 visors on 32 bit Raspberry Pi OS stopped at startup with an unaligned 64 bit atomic operation in bbolt, reported in the Skywire Telegram group by an operator with five of seven Pi 4 boards down. The bbolt fork had moved a field off an 8 byte boundary on 32 bit platforms. A GOARM=7 build under qemu reproduced it and the fixed tree ran for three minutes without it. **`6604`** adds the v1.3.120 changelog and **`6605`** drops the old bbolt sums from go.sum.

To catch this kind of fault earlier, **`6606`** runs the whole tree as 386 on every push and **`6608`** fails that lane only on misaligned atomics and build errors. **`6607`** builds the Docker images with Go 1.27.5, which go.mod now requires.

### Skywire: Skychat and Interface

**`6610`** shows stored room history, selects text and scrolls freely on a phone. **`6611`** puts a fetch button on a file card whose bytes are missing, and **`6600`** requests the pictures that a history page shows. **`6601`** waits for the whole attachment before the Telegram bridge relays it, and **`6602`** redials the visor after a name lookup finds it shut down. **`6599`** sets the transport port beside the public switch.

### Skycoin

**`skycoin#3392`** warns in the wallet only about its own pending transactions, and **`6609`** takes that change into Skywire.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#8`** by mrpalide times the stop of a CX program by the end of its process. The Windows check had failed once on the M6 merge. The stop waited for the record of the end, which is made after the log file is closed, so a slow close could make the stop kill a process that had already ended. A process now says that it has ended before anything is closed for it. The cause is the most likely one and was not measured on the runner.
