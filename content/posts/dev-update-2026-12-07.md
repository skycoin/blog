+++
date = "2026-12-07"
tags = ["Development", "Skycoin"]
title = "Skywire Development Update — December 7, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The seventh of December had one merged change in the Skycoin organization. mrpalide added the WireGuard transport to skycoin-cx-tuntap.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#3`** is milestone M2. It adds a transport between two machines with WireGuard, with one device moving the packets of the adapter. The private key stays in memory and is in no log line, error or CLI output. The server makes its key pair at the first start, and `tuntap-cli key` prints the public key. One program has two roles, client and hub, and a configuration with no role is a client, so a new installation opens no port until an administrator makes it a hub.
