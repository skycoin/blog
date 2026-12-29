+++
date = "2026-12-28"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 28, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty eighth of December released [v1.3.147](https://github.com/skycoin/skywire/releases/tag/v1.3.147) and [v1.3.148](https://github.com/skycoin/skywire/releases/tag/v1.3.148). Copies on the Files page are faster and have no time limit, and Skywire for Windows can live in another folder. A service for Windows is ready for v1.3.149.

### Skywire: Files

**`6905`** downloads faster in the Files tab, and **`6934`** uploads faster. A test file had gone up at 0.8 MB/s and now goes at more than 4 MB/s. **`6923`** removes a time limit that broke off longer copies. **`6921`** makes a direct connection to the other visor first, so two devices of one network copy at the speed of that network.

**`6904`** and **`6907`** repair drives that show the files of a visor. A folder with one unreadable entry can be listed, and a file lock no longer stops a write. **`6909`** says so when a visor cannot keep a saved drive.

### Skywire: Windows

**`6929`** lets the visor run as a service on Windows. `skywire service start`, `stop`, `restart`, `status`, `enable` and `disable` now work in the same way on Linux, macOS and Windows. With `--user` they need no administrator rights. The service is off after the install, as on Linux.

**`6916`** allows another install folder, such as one on drive D, and takes the key and the data along. **`6935`** opens the page of the visor when it can be shown. The browser had opened too early and showed an error.

### Skywire: The Tray Menu

**`6908`** opens the web UI from the tray menu again, and **`6910`** shows the menu in the language of the system. **`6931`** connects the tray again after a restart of the visor. **`6932`** lets it ask the visor for the lists of VPN servers and proxies.

### Skywire: Skychat and the Browser Visor

**`6934`** also stops a wrong private message. A group file that failed to arrive had appeared as a message from the member who posted it. **`6935`** makes the visor list appear at each start of the browser visor. It had stayed on the start page in some starts.

### Skywire: Layers

The packages of Skywire are sorted into layers, and a check now keeps them in order. With **`6914`**, **`6915`**, **`6917`** and **`6918`** no package imports from a higher layer, and no two systems of one layer import each other. **`6920`** and **`6922`** keep the base layer small and write down what belongs there. A package of the base layer has to work without Skywire and has to be used by several systems. **`6924`** lets CXO nodes run without DMSG.

### Skywire: Other

**`6912`** no longer counts a relay as a DMSG server. **`6913`** writes files for their owner only. **`6927`** marks a release as the latest one only when its checksums are there. **`6906`**, **`6919`**, **`6926`** and **`6930`** fix tests and small faults, and **`6925`** and **`6933`** update dependencies. **`6911`** has the newest Skycoin wallet and the changelog of v1.3.147.

### Skycoin

**`3402`** puts the address actions of a browser wallet above its list. **`3403`** adds the layer check.

### CX: One Way Out to the Host

CX is getting one fixed list of commands, the host ABI, for everything a program asks of the computer. Files, the clock and random numbers use it now. The network and folders follow. **`934`**, **`936`** and **`940`** add these commands. **`939`** records them and replays them, so a run can be repeated exactly. **`950`** to **`952`** made a command three times as fast, from 155 to 51 nanoseconds.

**`941`** to **`949`** and **`957`** to **`964`** move what touches the computer out of the core. The state of a run is held in the run, and two runs in one process do not disturb each other. The compiler opens no file and reads no clock.

**`965`** to **`968`** say what a run does at any moment and add a command that waits.

### CX: Tiers and Safety

**`924`** to **`929`** sort the CX packages into tiers and check them. **`953`** to **`955`** and **`963`** return an error for bad input where the compiler or the run had stopped with a panic. **`958`** gives a native program a stack of fixed size.

### CX: Two Ways to Use an LLM

**`969`** to **`971`** write down two modes for CX programs that use an LLM. In the attended mode a person waits and sees what happens. In the asynchronous mode the program gives a context away and reads the answer later. It cannot see the time, the order of the answers or a passing failure, so it always gives the same result for the same answers. **`972`** adds the first commands of the asynchronous mode.

### CX Agent

skycoin-cx-agents **`111`** to **`113`** keep the whole conversation and count its tokens. With **`117`**, **`118`** and **`120`** to **`122`** a failed turn is an event and leaves the conversation as it was. The user can send the failed request again or write a new message. **`116`** puts the agents under the AGPL-3.0.

### CX Libraries and the Android Playground

skywire-cx **`18`** to **`26`** sort its packages into tiers and split large files into small, numbered ones. The [Android playground](https://github.com/skycoin/skycoin-cx-playground-android) got a store listing, a pinned build and clearer questions with **`92`** to **`101`**. Programs from the network are off until the user turns them on.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.147 and 1.3.148.
