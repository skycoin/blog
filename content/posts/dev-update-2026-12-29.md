+++
date = "2026-12-29"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 29, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty ninth of December released [v1.3.149](https://github.com/skycoin/skywire/releases/tag/v1.3.149) and [v1.3.150](https://github.com/skycoin/skywire/releases/tag/v1.3.150). Skywire for Windows can run as a service now, and uploads on the Files page are several times faster. The releases contain important security fixes, so please update.

### Skywire: Files

**`6940`** adds a button that cancels an upload. A canceled upload leaves no unfinished file behind, and a file name that is already taken gets a clear message.

The next release brings more. **`6946`** shows the start folder, the drives of a Windows computer, the shared storage of a phone and USB drives. Folders can be saved there too. **`6950`** shows how much of an upload is sent, and its speed.

### Skywire: Direct Connections

**`6945`** tries several types of direct connection at once for the Files page and the terminal, and goes on trying in the background. In a test between two phones only WebRTC had worked, and it needed 7 seconds. The page had stopped waiting before that.

**`6948`** lets the Files page connect directly to a phone on mobile data. Such a phone saves data and refuses automatic connections, and the page had asked for one of those. The phone also remembers now after a restart that it has to save data. **`6941`** says in an error that the local addresses were tried as well.

**`6945`** and **`6948`** come with the next release. Nobody has tried them between two phones yet.

### Skywire: Windows

**`6938`** keeps the Windows service when the Skywire folder holds files such as contacts or mail. The installer had not registered the service in that case.

With **`6947`**, in the next release, the tray icon appears at each login while the service starts at boot. The icons on the desktop and in the Start menu open no console window while the service runs. The entry for the VPN page in the tray menu is no longer gray.

### Skywire: Chat and Times

**`6940`** opens the chat of a remote visor faster, because the page asks for its parts at once. **`6939`** shows times in the time zone of the browser. An Android phone had always shown UTC.

### Docker Files

Every Docker file now has the name of its image, such as `docker/dmsg-server.dockerfile`. This is **`6943`** in Skywire, **`376`** in DMSG, **`80`** in the CX playground and **`103`** in the Android playground. The names of the images stay the same. **`80`** also makes the image of the playground server build again.

### CX: Names That Say What They Are

Most of the work on CX went into names. **`982`** writes down how to test a name, and **`992`** checks the names of commands, fields, library functions and Docker files.

**`986`** and **`991`** rename the commands of the host ABI, the fixed list of commands for everything a program asks of the computer. A name now says the object, then the verb, then what the verb needs. **`993`** and **`995`** to **`998`** rename the functions of the libraries. A function ends with its verb, then with `Fof` when it changes no data or with `Fon` when it changes data. `os.Open` is now `os.FileWithReadAccessOpenFon`. **`983`**, **`985`**, **`1000`** to **`1007`**, **`1009`** to **`1011`** and **`1013`** do the same for the Go code.

Older CX programs have to use the new names. The compiler refuses an old name and says the new one, and the language guide lists them all.

### CX: One Program, Many Runs

**`1014`** to **`1016`** separate the compiled program from its run. Each run has its own memory, stack and heap, so one compiled program can run several times at once. A test runs a program eight times together, and each run prints the same as a run alone.

**`988`** adds a server that runs the CX code of several agents in one process. Each environment has its own files in memory, its own clock and its own random numbers. **`979`** adds the host that keeps all of this in memory, and **`978`** and **`990`** limit its files.

### CX: Files and Folders

**`1017`** adds six commands for files and folders to the host ABI, and **`1018`** adds two that copy bytes without a buffer. **`977`** runs the same programs on every target in one test. **`1012`** returns an error for a number that is too large for `Atoi`, where the result had been wrong.

### CX Agent

skycoin-cx-agents **`123`** and **`124`** make the asynchronous mode work. A CX program gives several contexts to an LLM and reads the answers in its own order. The executor repeats a request that failed for a passing reason. A request that needs a person, for example because a key was refused, waits on a list. The tests use a stand-in model, and no real LLM was used yet.

### CX in the Browser

[CX OS](https://github.com/skycoin/skycoin-cx-playground) can now compile and run CX programs in its terminal. **`79`** adds `cx`, `cx check` and `cx build` there. A program ends with Ctrl+C or after 60 seconds. With **`77`** the agent window offers to send a failed request again.

### CX TunTap

[skycoin-cx-tuntap](https://github.com/skycoin/skycoin-cx-tuntap) released version 0.1.1 with installers for Windows, macOS, Linux and Android. **`19`** turns the Android app on again after an update when it was on before.

### Licences

[cx-tcell](https://github.com/skycoin/cx-tcell) and [cx-sound](https://github.com/skycoin/cx-sound) are under the BSD-1-Clause licence. The site of the CX playground and the Android playground contain the agent code, so each is distributed as a whole under the AGPL-3.0. The games and chaosrack on the site are separate programs and not part of that. The code of the two playgrounds itself stays under BSD-1-Clause.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to versions 1.3.149 and 1.3.150. The apt and pacman repositories have 1.3.150.
