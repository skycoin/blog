+++
date = "2026-12-05"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 5, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The fifth of December released [Skywire v1.3.117](https://github.com/skycoin/skywire/releases/tag/v1.3.117). A visor can now run the CX agent and its web interface as apps, and a stopped app's logs can be read. mrpalide started skycoin-cx-tuntap, and the CX repositories cut their tests down to the functional and integration kind.

### Skywire

**`6512`** adds the v1.3.117 changelog. **`6504`** runs cx-agent in the visor as the in process app `cx-agent`, **`6513`** runs the agent server and its web interface as the app `agent-server`, and **`6514`** opens that interface from the apps list. **`6507`** reads the logs of an app that has stopped, and **`6508`** finds app log lines when the query time is in another time zone.

**`6509`** lets `pty start` run in the phone app's shell, and **`6511`** starts the host user's own shell as a login shell. **`6503`** builds the persist helpers of the pty fs mount only where mount uses them. **`6505`**, **`6506`** and **`6510`** fix the Windows build and the Windows lint and Android size lanes on develop.

### Skycoin

**`skycoin#3364`** gives test outputs a non zero block sequence, and **`skycoin#3365`** replicates four dependency updates.

### skycoin-cx-tuntap

skycoin-cx-tuntap is a new repository by mrpalide, which captures the traffic of a Windows machine through a TUN adapter. **`skycoin-cx-tuntap#1`** is the first milestone, M0. It adds the repository layout, an offline build from `vendor/`, the Wintun files with their checksums, three programs that print their version, the build and check tools, and a CI workflow for check and build.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#766`** and **`skycoin-cx#767`** keep only functional and integration tests in the first tiers, and **`skycoin-cx#764`** adds the test policy and the test inventory. **`skycoin-cx#762`** and **`skycoin-cx#763`** add the naming workflow and the rule that one name holds one concept, and **`skycoin-cx#765`** checks representation words and adds `-references`. **`skycoin-cx#761`** builds the TinyGo job with the TinyGo fork.

The same test change landed in skycoin-cx-fiber (**`skycoin-cx-fiber#6`**), skycoin-cx-forth (**`skycoin-cx-forth#12`**) and skycoin-cx-agents (**`skycoin-cx-agents#45`**). **`skycoin-cx-fiber#7`** tests pay refusals and split rounding in the fiber node.

In skycoin-cx-agents, **`skycoin-cx-agents#39`** and **`skycoin-cx-agents#40`** move the in process runner and the server into packages, **`skycoin-cx-agents#41`** builds the web interface with TinyGo and **`skycoin-cx-agents#46`** commits it gzipped. **`skycoin-cx-agents#47`** runs `-turn-runner` in process without a cx binary, and **`skycoin-cx-agents#48`** sends a backend's requests through a proxy. **`skycoin-cx-agents#42`** to **`skycoin-cx-agents#44`**, **`skycoin-cx-agents#49`** and **`skycoin-cx-agents#50`** qualify names and apply the R6 rule of the naming standard.
