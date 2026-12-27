+++
date = "2026-12-27"
tags = ["Announcements", "Skywire", "Skycoin", "CX"]
title = "2026 in Review: Skywire, Skycoin and CX"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

On the evening of January 1, 2026 we released Skywire v1.3.32. On December 27 we released [v1.3.144](https://github.com/skycoin/skywire/releases/tag/v1.3.144), the 109th regular Skywire release of the year. In between, about 4,400 pull requests were merged into Skywire and more than 1,200 into the other Skycoin repositories. Skycoin had six releases of its own, and in November the CX language came back into active development. This post looks back at what all of that added up to.

### One Program

At the start of the year Skywire was spread over several repositories and programs. By March the `skywire` command was one binary that also holds the Skycoin node, wallet and explorer. In April dmsg moved into the Skywire repository. Installers for Windows and macOS joined the Linux packages. In October `skywire sh` put a shell and the whole command set into one program.

### Faster and More Private Routes

[Route multiplexing](/posts/skywire-route-multiplexing/) arrived in March, so one connection can use several paths at once. It took most of the year to make it good. A separate return path, forward error correction, standby tunnels and much larger stream windows followed between August and October. A [routing policy](/posts/programmable-routing-policy/) written by the user can choose the paths since the end of May.

Not everything we tried stayed. A distributed hash table for discovery was added in April and removed in May, because publishing the same records over CXO was simpler and more reliable. A binding for post-quantum identities was in the code for one day in December, until we saw how much it added to every record.

The post-quantum handshake did stay. Up-to-date visors combine the classical key exchange with ML-KEM-768 since June, so traffic recorded today stays protected unless both are broken. Skywire's own services also stopped depending on plain HTTP. A visor now reaches them over skynet, Skywire's own transports, or over dmsg.

### A Visor in a Browser Tab

In June a visor ran inside a browser tab for the first time. In September the complete `skywire` binary did, with its terminal, its desktop and its interface. It opens transports to other visors like an installed one, and it needs nothing but a web page. You can try it at [skywire.dev](https://skywire.dev).

### Talking, Mail and Files

Skychat began the year as a simple chat program. It now has [end to end encrypted pairing](/posts/skychat-pairing-e2e-encryption/), [groups](/posts/skychat-group-messaging/), calls, voice messages, files and a bridge to Telegram, and the same page works in the browser, on the desktop and on a phone. In September every visor got a mailbox that needs no mail server and no domain, and since the end of October mail also reaches visors that are offline.

Working on another machine became easy too. Terminal sessions survive a lost connection. `skywire cli scp` and `skywire cli rsync` copy files between visors, a remote folder can be mounted like a local disk, and since December the interface has a Files tab.

### VPN and Proxy

The VPN gained a [router mode](/posts/the-skywire-vpn-router/) in July, which carries a whole network and not only one computer. SkyDNS makes `.dmsg` and `.skynet` names work in every program. In December the VPN client learned to reconnect after a dropped session while its killswitch stays up, and to put routes and DNS settings back after a crash.

### On the Phone

Skywire Mobile, the Android app by mrpalide, had 16 releases this year, with VPN, chat and wallets. Beside it, the full Skywire program with its terminal now runs on Android as well.

### Skycoin

Skycoin went from v0.28.3 in February to v0.28.8 in November. One binary now holds the node, the wallets, the explorer and the command line, and anybody can [create a fibercoin](/posts/guide-creating-a-fibercoin/) with a config file. The wallets handle several coins and restore BIP44 accounts, and one wallet keeps its keys in the browser and needs no node on your computer. They warn about addresses whose public key is already on the blockchain, which a future quantum computer could attack, and help to move the coins.

In December the old Angular interfaces were removed. The Skywire hypervisor, the Skycoin wallet and the explorer now share one light interface rendered by the server.

### CX

CX is Skycoin's own programming language. On November 17 its scattered repositories were merged into [skycoin-cx](https://github.com/skycoin/skycoin-cx), and 555 pull requests followed there in under six weeks. CX has a new virtual machine, numbered language revisions, function values and bindings for the Go standard library. Its programs run in the [browser playground](https://skycoin.github.io/skycoin-cx-playground/), on Android and inside a visor.

CX programs also draw with OpenGL and WebGL and play sound. [DEEPLINE](https://skycoin.github.io/skycoin-cx-playground/os.html) is a complete desktop written in CX. There is a coding agent written in CX, and chain mode moved into its own repository, cx-chain. With skycoin-cx-tuntap by mrpalide, a CX program can decide what happens to the network traffic of a machine.

### Under the Hood

Much of the work is hard to see. An idle visor no longer wakes every second, which saves battery on a phone, and the feeds of the network's own services became much smaller. Skywire also compiles with TinyGo, and since October every release has those smaller builds beside the regular ones. Release checksums are signed since November.

In December we went through the whole Skywire code, section by section, and fixed what we found. The latest releases contain important security fixes from that work. **If your visor runs anything older than v1.3.144, please update now.**

### What Comes Next

The next step for CX in Skywire is to load CX apps while the visor runs, so that an app can be installed without a new Skywire release.

Thank you to everybody who ran a visor this year, tested a build the day it came out, or told us what was broken. Many of the fixes above began with one of your messages. The [daily development updates](/tags/development/) since March have the details.

Happy New Year!
