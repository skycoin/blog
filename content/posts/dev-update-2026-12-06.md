+++
date = "2026-12-06"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 6, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The sixth of December was a quieter day. Skywire got fixes for the reverse proxy and the VPN client, and the CX repositories carried the naming standard through every tier. In skycoin-cx-tuntap, mrpalide added the Windows adapter.

### Skywire

**`6515`** dials a fresh remote connection for every reverse proxy accept. **`6518`** gives a restarted VPN client its VPN environment. **`6517`** links the skychat, VPN, skydex and wallet apps from the new interface and the hypervisor interface, and **`6516`** floats the label on form fields that have a placeholder.

### skycoin-cx-tuntap

**`skycoin-cx-tuntap#2`** is milestone M1 by mrpalide, with the Wintun adapter, the server as a Windows service and the CLI with `status`, `up` and `down`. On macOS and Linux the programs only say that they do not run there yet. The check tool and CI now cover the Windows files too.

### CX

skycoin-cx is the modernized CX language, with chain mode. The rest of the tiers keep only functional and integration tests (**`skycoin-cx#768`**, **`skycoin-cx#769`** and **`skycoin-cx#771`**), and **`skycoin-cx#772`** moves the CX test programs into functional and integration folders. **`skycoin-cx#773`** to **`skycoin-cx#779`** rename the names on the naming check's allowlist tier by tier, from t0 to t6. **`skycoin-cx#770`** catches the compiler library handle refusals.

**`skycoin-cx-agents#51`** renames the R6 names there, and **`skycoin-cx-agents#61`** keeps `run_cx` file names from setting cx flags. **`skycoin-cx-playground-android#90`** keeps only functional and integration tests.
