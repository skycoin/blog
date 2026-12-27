+++
date = "2026-12-26"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 26, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty sixth of December released [v1.3.141](https://github.com/skycoin/skywire/releases/tag/v1.3.141), v1.3.142 and [v1.3.143](https://github.com/skycoin/skywire/releases/tag/v1.3.143). Pairing works again in the chat page, and it got back what the old page could do. The documentation was checked against the program, and many faults in the VPN, the proxy and group chat were fixed.

### Skywire: Please Update

v1.3.143 has important security fixes, and everyone should update. Details follow in a later release. v1.3.142 had no packages, so an update from v1.3.141 brings the changes of both.

### Skywire: Skychat Pairing

**`6833`** brings pairing back to the chat page. A request shows a notice, the window follows the answer by itself, and paired peers are in the chat list and the contacts. The side that asked now gets the messages of its peer, which it had missed until a restart, and the messages of a pair are kept in the history.

**`6832`** lets a cancelled pairing be removed from the list. **`6844`** makes pairing again with a removed contact work, so both sides can read each other.

### Skywire: Skychat Messages

**`6835`** restores what the new chat page had lost. A message that fails to send stays in the box with the reason, and a slow one is no longer sent twice. Quiet direct chats stay in the list. Saved Messages, throwing away a recording, renaming and removing contacts and banning room members are back.

With **`6844`** a group message that arrives before its key is shown once the key comes, and a post that could not be published is reported as failed. A received file no longer replaces another one of the same name.

**`6854`** keeps group records that were lost at a restart or when two changes came at once, among them the member list, bans and invites. A deleted message no longer comes back.

### Skywire: VPN and Proxy

**`6842`** makes the HTTP proxy of skysocks-client send HTTPS connections through the proxy too. The VPN server gives every client its own subnet, and the client no longer hangs after a failed system call and cleans up before it ends.

**`6855`** puts the routes and DNS settings of the machine back once, and only those the VPN changed. The server could remove a firewall rule of the operator before, and a client that crashed could leave a machine without working DNS.

**`6856`** stops the proxy from cutting or damaging plain HTTP transfers. A quiet reply was cut after 15 seconds and now has 5 minutes, which `relay.quiet_timeout` can change. A request after an upload on the same connection is answered, and split downloads are put together correctly.

### Skywire: Transports and Routing

**`6834`** makes sudph try every known address of a peer. It had never got past the first, because a UDP dial succeeds without an answer. A visor that relays streams is no longer held up by one slow destination, and the browser visor frees WebRTC connections that the peer closed.

The same change lets a dmsg client whose clock had run ahead update its entry again. **`6839`** keeps a tunnel working when its first data overtakes the handshake, and lets both ends follow a late answer.

### Skywire: Memory and Shutdown

**`6851`** fetches only the days of transport metrics that are shown. The Transports tab had loaded all 30 days, 641 MB, to show one. It also fixes a deadlock that could block every feed of a visor, and makes `halt` always end.

**`6862`** brings deployment services inside a visor back after the visor was suspended or restarted. **`6857`** keeps stored objects while they are in use and tries a failed publish again, **`6852`** retries a broken connection to a feed after a second instead of a minute, and **`6853`** frees the hypervisor's address when a visor is closed right after its start.

### Skywire: Configuration and Documentation

**`6848`** makes `skywire.conf` decide in autoconfig. `ISHYPERVISOR=false` had been ignored, and the Windows start script wrote over the file each time. The macOS installer now runs `skywire autoconfig`, as the Linux packages do.

**`6849`** compares every guide with the program and corrects what was out of date, and a test now checks the commands and links in the documentation. The comparison also turned up faults in the program. `MINHOPS=1` and `CASCADE=false` in `skywire.conf` were ignored when the old config had another value, and every value in the file now counts. **`6850`** offers two survey options on every machine.

### Skywire: Other

**`6831`** no longer takes an Android visor for one that runs as root in the Files tab. **`6836`** and **`6846`** leave the link preview image and the reward pages out of the mobile library, the latter saving 1.5 MB. **`6837`** fixes a test on macOS, and **`6840`** and **`6858`** shorten comments. **`6830`**, **`6838`** and **`6845`** add the changelogs.

The changes from **`6848`** on came after v1.3.143 and are part of the next release, v1.3.144.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.141 and 1.3.143.
