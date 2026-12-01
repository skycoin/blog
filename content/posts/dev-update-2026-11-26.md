+++
date = "2026-11-26"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 26, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty sixth of November brought a harder check on the IP a visor claims for rewards, group chat history that lives on disk, a Chinese wallet translation, and a rename of nearly every directory and exported name in skycoin-cx. TinyGo can now build cx.

### Skywire: Rewards

The reward survey's `ip_address` is written by the visor and was never checked, so a modified visor could report a different IP per instance and get around the limit of shares per IP. **`6324`** counts a visor at the IP a dmsg server signed. **`6326`** finds virtual machines on arm, where the CPUID field is an empty stub and a VM was paid as a bare machine, and finds visors that share one machine. **`6339`** drops bandwidth between visors on one host by the signed IP and the machine, where the old check trusted the IP each survey claimed, and **`6337`** updates the presence pool header to say so.

### Skywire: Chat and Storage

**`6322`**, **`6329`**, **`6325`** and **`6328`** keep settled sub-trees of a CXO feed in the store and not in memory, deliver store-backed changes in chunks, mark each object once in the startup sweep, and delete a Root's objects in one transaction. A group publisher with 50k messages took 13.9 seconds to close before the last of these. **`6323`** drops the batch delay on stores that do not sync. **`6330`** keeps a group's settled history on disk, where the owner had held the whole feed at about 1.3 KB per message, and **`6331`** bounds group history per group, where one file passing 10 MB had refused every group's writes. **`6332`** keeps deleted groups deleted after a restart, and **`6327`** holds back the first dial to a new subscriber after **`6320`** made two dials overlap in CI.

**`6334`** makes the Skychat address book the visor contact book, so a contact added on the hypervisor Contacts page shows in both. **`6338`** counts only dmsg servers as dmsg servers, where a visor with 9 servers in discovery printed 28 connected and counted the skynet relay sessions. **`6333`** takes in the fix that makes `skywire skycoin daemon` report 0.28.8. **`6335`** and **`6336`** translate the pages a Chinese user saw in English.

### Skycoin

**`skycoin#3343`** adds a simplified Chinese translation to the wallet and its ui2 pages, which only had English and Spanish. **`skycoin#3342`** takes the version from the Go build info, so a node built without ldflags no longer reports 0.28.7.

### CX

skycoin-cx is the modernized CX language, with chain mode. Most of the day applied its naming rules. **`skycoin-cx#572`** to **`skycoin-cx#576`** rename vague names and names with an `is` or `has` prefix, **`skycoin-cx#577`** and **`skycoin-cx#578`** put the subject before the verb in exported names, **`skycoin-cx#588`** to **`skycoin-cx#590`** stop repeating the package name, write underscore names in Java type style and write out abbreviations, and **`skycoin-cx#592`** to **`skycoin-cx#596`** move every directory to a `t<N>-cx-<layer>-<subject>` name. **`skycoin-cx#573`** splits the program files package by subject, and **`skycoin-cx#583`** and **`skycoin-cx#591`** check the directory names in `make check-names`. **`skycoin-cx#582`** fixes the grammar files the renames had missed.

**`skycoin-cx#584`** builds cx with TinyGo, **`skycoin-cx#585`** writes a VM image that runs with no parser for microcontrollers, **`skycoin-cx#586`** links the LLVM target with TinyGo and cross compiles for its targets, and **`skycoin-cx#587`** builds the TinyGo targets and runs the VM in QEMU in CI. **`skycoin-cx#579`** and **`skycoin-cx#581`** fix starting on js/wasm, where cx panicked without a user and a core could not read its own file, and **`skycoin-cx#580`** refuses a disabled operation on every run path. **`skycoin-cx#597`** ports the 2021 benchmarks to the comparison suite.

### CX Playground for Android

skycoin-cx-playground-android is the Android CX playground and micro agents. **`skycoin-cx-playground-android#56`** pins the first published skycoin-cx release, v0.9.0-alpha1, and **`skycoin-cx-playground-android#57`** runs that release on the desktop in tests. **`skycoin-cx-playground-android#58`** passes cx the port folder so the tests run on cx.wasm, where about 90 file paths went over the 12 KB limit for arguments. **`skycoin-cx-playground-android#59`** lets the micro agents choose the model provider and turn memoizing off, and **`skycoin-cx-playground-android#60`** adds a table of CX capabilities by platform.
