+++
date = "2026-11-23"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 23, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty third of November brought `cx build` to skycoin-cx and a new set of language rules, and the Android CX playground gained a test rig and its first micro agents. Skywire had one change.

### Skywire

**`6305`** lets the reward system read transport discovery inside the same process when both run in one visor. Bandwidth collection asks the transport discovery store directly and skips the 48 MB JSON body.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#482`** adds `cx build program.cx -o out`, which writes one executable, the new `cx-core` binary with the serialized program appended. **`skycoin-cx#495`** puts file access, networking and `os.Run` behind one `LibraryCall` opcode as the system libraries file, net and process, and **`skycoin-cx#496`** links a system library into the built core only when the program calls it.

Two language rules arrived. **`skycoin-cx#497`** has a function name each global it uses in a `global` statement at the top of its body, and bans shadowing. **`skycoin-cx#499`** lets an import bring names into scope as shorthands that compile to `pkg.name`, and **`skycoin-cx#501`** documents it along with the new language version.

**`skycoin-cx#481`** and **`skycoin-cx#483`** infer global types, order initializers and take whole compound result types for `:=`. **`skycoin-cx#493`** fixes string escapes, `printf` of `%s` and `%%`, compound literals and three level indexes. **`skycoin-cx#494`** runs the collector as a tick of the main loop, not inside the allocator, and **`skycoin-cx#488`** lists every place the interpreter reaches the collector. **`skycoin-cx#502`** and **`skycoin-cx#503`** finish naming built-ins and globals by integer id. **`skycoin-cx#489`** adds a tool that lists every declared Go and CX name as CSV, **`skycoin-cx#490`** adds numbered decisions to `AGENTS.md`, and **`skycoin-cx#498`** rewrites the README to describe the project as it is.

### CX Playground for Android

skycoin-cx-playground-android is the Android CX playground and its micro agents. It lists CX apps and runs them on the phone. **`skycoin-cx-playground-android#3`** moves it to the new fixed opcode table of skycoin-cx, where registering the app package had panicked at startup.

**`skycoin-cx-playground-android#4`**, **`skycoin-cx-playground-android#8`**, **`skycoin-cx-playground-android#10`** and **`skycoin-cx-playground-android#12`** build an emulator test rig. It is a headless Android emulator image with a driver that installs the app over adb, injects text, keys and taps, checks rendering, and runs TCP and UDP tests with injected delay, loss and capture. The driver now waits until input reaches the program, since an ENTER sent first was lost in about 4 of 12 runs.

**`skycoin-cx-playground-android#5`** adds a benchmark suite app that runs the six skycoin-cx comparison programs at phone scale on the old executor and the VM and reports the median time, and **`skycoin-cx-playground-android#13`** records where its results collector runs, at bench.skywire.dev.

The micro agents are small AI agent programs written in C. **`skycoin-cx-playground-android#6`** ports femtoclaw to CX with deterministic replay, and **`skycoin-cx-playground-android#7`** ports mimiclaw and zclaw the same way. **`skycoin-cx-playground-android#9`** ports the file tools those agents run on the host and tests every tool and ordered pair of tools. **`skycoin-cx-playground-android#11`** lets an app hold its program as serialized IR or as Forth for skycoin-cx-forth, and **`skycoin-cx-playground-android#20`** is the design for signed program distribution.
