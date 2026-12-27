+++
date = "2026-12-20"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 20, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twentieth of December was a Sunday, and nothing was merged into Skywire. The work of the day was on tuntap for macOS.

### skycoin-cx-tuntap

skycoin-cx-tuntap captures the traffic of a machine through a virtual network adapter, and a CX program decides what happens to each connection. It ran on Windows only. mrpalide began milestone M7, which brings it to the Mac, in **`skycoin-cx-tuntap#10`**. The pull request was merged three days later.

On this day it got the macOS adapter, the setting of addresses, routes and DNS servers, and a background service that macOS starts itself. The network lock, which keeps traffic from leaving around the adapter, uses the firewall that comes with macOS. The CX programs run under an account of their own with few rights.

The rest of the day went into tests that need administrator rights on a real Mac. The first runs found faults that the other tests could not, among them that traffic from the machine to its own address on the adapter got no answer.

### Libraries

The Go libraries that the Skywire desk and terminal are built on, among them desk, websh and progterm, took dependency updates.
