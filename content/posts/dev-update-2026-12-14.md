+++
date = "2026-12-14"
tags = ["Development", "Skywire", "Skycoin"]
title = "Skywire Development Update — December 14, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The fourteenth of December was a short day. Skywire fixed the dmsg server's generated config, and the mesh browser shows a site's own error page.

### Skywire

**`6615`** makes a generated dmsg server config start, and **`6616`** makes the dmsg server follow `discovery_dmsg` after the config generation change. **`6613`** shows a site's own error page in the mesh browser of the wasm desk. **`6614`** reports statfs on a pty fs mount so file managers can create files there, and **`6612`** moves the webrtc fork to upstream v4.2.30.

### skycoin-cx-tuntap

mrpalide kept working on the fixing milestone in skycoin-cx-tuntap. The work covers a CX program that handles connections, and the commands and window for it, and TCP refusals that answer with the sequence of the SYN. It merged the next day.
