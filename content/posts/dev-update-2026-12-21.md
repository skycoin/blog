+++
date = "2026-12-21"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 21, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty first of December fixed faults around forwarded ports, chat groups and contacts in Skywire, which were released the next morning in v1.3.135. The Docker image has a current `latest` tag again, and browser wallets show payments to new addresses by themselves.

### Skywire: Forwarded Ports

**`6744`** applies the dmsg and skynet switches of a forwarded port at once. A port whose dmsg switch was turned off, or a forward that was removed, had stayed reachable over dmsg until the visor restarted. Operators who forward ports should update and restart. A forward with a different local port now works over skynet too, where it had only answered on dmsg.

**`6748`** gives each forwarded port an access table in the Skynet tab. It shows which keys use the port, how many connections they hold and when they were last seen. The whitelist is edited there one key at a time, and removing the last key warns that the port then opens to everyone.

**`6745`** makes forwarded ports open by their `.skynet` name with SkyDNS or the VPN mesh gateway alone. Without a resolving proxy in the visor, only port 80 and ports also served over dmsg had been reachable that way.

### Skywire: Chat Groups After a Restart

**`6738`** keeps a database that another visor still has open. When a visor was restarted in the same terminal window, the old one could still hold the file with the chat groups. The new one took the busy file for a damaged one, moved it aside and started with an empty list.

Only a fault in the content counts as damage now, and the old visor releases the file properly. Groups lost this way can be brought back by renaming the file that was set aside, and the changelog says how.

### Skywire: Contacts and Pages

**`6746`** shows a contact's base32 key next to the hex one, since that is the form that fits in a browser address. Each contact gets an Edit button, and the form keeps the services stored with a contact, which it had dropped when saving.

**`6747`** keeps the tab bar on one row while a page loads. It had shown on two rows for a moment, so the chat jumped each time another one was opened.

**`6743`** keeps a selection in a `skywire sh` window on its text while the visor logs to it, and adds a scroll bar to desktop windows.

### Skywire: Docker and Routing

**`6740`** pushes the `latest` tag to Docker Hub with every release. It had last been pushed in 2021. `skywire` is now also found by a shell inside the container, for example in the hypervisor's terminal, and the commands in the Docker guide work.

**`6741`** stops a false warning about the exit of a multipath tunnel. It had been logged every 5 seconds for tunnels that worked as designed. It now appears only when the exit had a better path and did not use it.

### Skycoin

**`skycoin#3399`** scans the bip44 wallets stored in the browser for used addresses whenever a wallet page opens. Payments to an account key go to a new address each time, and those did not show until Scan addresses was pressed. The scan needs no password. **`6742`** brings it to Skywire.

### CX

**`skycoin-cx#907`** takes the JSON package out of the Go bindings again, since the CX core stays free of JSON. 737 functions of 28 packages remain. **`skycoin-cx-playground#33`** updates chaosrack in the playground, whose flows draw at 60 frames a second.

### skycoin-cx-tuntap

mrpalide continued with macOS. The window of tuntap now runs there too, without cgo, and the CI builds and tests it on a Mac.
