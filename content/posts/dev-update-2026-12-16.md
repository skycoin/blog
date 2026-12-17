+++
date = "2026-12-16"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 16, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The sixteenth of December released five Skywire versions, from [v1.3.124](https://github.com/skycoin/skywire/releases/tag/v1.3.124) to [v1.3.128](https://github.com/skycoin/skywire/releases/tag/v1.3.128). A visor now tries skynet first for most of what it dials, an idle visor wakes far less often, and Android 10 and 11 phones no longer crash at start. The CX zombie survival game went from version two to version seven.

### Skywire: Skynet First

Each of these tries skynet first and falls back to dmsg, with a short bound on the skynet attempt. **`6655`** does it for `pty start`. Before, a blocked skynet path to the peer left `pty start` unconnected after 90 seconds, and on the same peer it now connects over dmsg in 7.7 seconds. **`6656`** covers `dmsg scp` and `dmsg cat`, **`6658`** covers the reward push, the hourly config refresh and the hypervisor's tpviz client when they fetch from the deployment services, and **`6659`** carries `.dmsg` browse requests over skynet first. **`6660`** adds `--via auto://<pk>`, which probes the target over skynet for five seconds and otherwise uses dmsg. **`6663`** makes `pty exec` honour `--rpc` and `SKYWIRE_RPC`, and **`6657`** logs why a pty fs mount falls back to dmsg.

**`6662`** keeps the visor's own skynet dials off the adaptive policy. With `routing.policy_per_dial = preset:adaptive` set for the whole visor, the visor's own direct and relay streams were refused, so dmsg over skynet, the deployment services, the resolver and the rpc bridge all fell back to dmsg servers. **`6664`** fixes a pty fs mount in auto mode to a phone on the same WiFi, which fell back to dmsg every time and logged only "context canceled". The dialer now sets up its direct transport inside the dial's time bound and tries the same LAN first.

### Skywire: Releases

**`6661`**, **`6665`**, **`6670`**, **`6673`** and **`6676`** add the changelogs for v1.3.124 to v1.3.128.

### Skywire: Android

**`6668`** stops the Android app dying on Android 10 and 11, with **`6666`** not opening the app info at first start before Android 11. **`6672`** lets an Android 10 phone share its storage, after a pty fs mount of an Honor X10 showed nothing. Android 10 gives an app scoped storage unless the manifest asks for legacy storage, and the app now asks for the storage permission at start below Android 11. **`6667`** shows an Android peer's shared storage for a root of `/`, and **`6671`** mirrors the Android setup calls. **`6669`** says why a pty fs mount cannot be listed.

**`6654`** keeps provider calls under the Files app timeout, **`6674`** pipelines mount writes and names the transport, and **`6675`** lists a folder again after a delete, rename or write. **`6677`** detaches a busy pty fs mount when it is removed or stopped, where a file manager that held it open had left it mounted and answering with input errors.

### Skywire: Idle Wakeups

These fixes cut how often an idle visor, mostly a phone, wakes. **`6679`** starts sudph on the first dial for a visor that is not public and does not autoconnect. An idle visor with the Android app's config held 33 inbound sudph transports, which kept the CPU and radio busy, and this was the battery drain reported in the Skywire Telegram group. **`6682`** makes a visor that opted out of the mesh refuse automatic inbound transports, where a phone ran a webrtc transport with about 1,100 wakeups a minute. **`6680`** pings only trackers that someone reads, **`6681`** stops once a second wakeups in the router and the transport manager, and **`6683`** releases the address resolver bindings feed after 15 minutes without a lookup.

### Skywire: Other

**`6651`** reports the real boot error of the desk and does not retry a module that cannot compile, **`6652`** keeps the route tree inside the routing card, and **`6653`** logs setup port probes at debug and not as untrusted setup nodes.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.124 to 1.3.128.

### CX Games

[skycoin-cx-games](https://github.com/skycoin/skycoin-cx-games) holds games written in CX, playable in the browser, and its zombie survival game can be played at [skycoin.github.io/skycoin-cx-games/zombie-survival](https://skycoin.github.io/skycoin-cx-games/zombie-survival/). Six versions came in one day. v2 adds a girl boss, frying pans, a workbench, protests and the outskirts. v3 gives it a night look in a late 1990s low poly style, with ladders, ledges and walkways, and fixes melee swings. v4 adds a clue trail, an army base, a battle bus, a metro and the first generator. v5 adds a zombie farm, a rock battle track and the invasion. v6 gives one draw per model, the coast, an oil rig, a secret base and an ending, and v7 adds the invaders as a revolutionary army and the Lenin hall.

The repository holds an improvement loop task folder and the review of each version.

### CX Libraries

skycoin-cx-sound, the synthesizer for CX programs, and skycoin-cx-tcell, the terminal screen library, only took dependency updates on this day.
