+++
date = "2026-11-30"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 30, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The thirtieth of November moved Skywire, Skycoin and skycoin-cx to Go 1.27.4 for a standard library fix. The address resolver's bindings feed got much smaller, a crash loop in visors was fixed, group chats gained pinned messages and permissions, and a CX chain can now run as transactions on a Skycoin fiber chain.

### Skywire

**`6387`** and **`6390`** require Go 1.27.4, which fixes GO-2026-6859 in `net/http`, and move the Docker images and the netview module to it. **`6408`** fixes a crash loop with a nil dereference in `pickCarrier`. A visor that had folded a dmsg server re-registered without its server section, but discovery kept the key in its server list, so entries with no server half are no longer handed out or dialed. **`6406`** drops the sudph port from the address resolver's bindings feed, which sent about 36 GiB a day to its subscribers, mostly buckets rewritten because a peer's sudph port changed. **`6407`** records why sudph control sessions end, to find the churn that was hidden.

Skychat: **`6396`**, **`6397`** and **`6399`** add pinned messages, member permissions and slow mode to groups, with the protocol, the RPC and CLI, and a pinned bar and permissions screen in rooms. **`6391`** relays attachments between Telegram and the group, where the bridge had sent only text lines, and **`6392`** limits the size of received files with two app flags, so a peer cannot fill a node's disk. **`6393`** and **`6395`** move that size check off a path CodeQL traced to the request, and **`6394`** fixes attachment names on Windows.

Mail: **`6388`** accepts a bare public key as a recipient, and **`6389`** makes unread mail stand out and adds mark unread. **`6402`** builds a 32 bit ARM APK of the sh Android app beside the main one, since TV boxes with a 32 bit userland refused it. **`6405`** adds a link preview card to the web pages, and **`6409`** fixes gosec and descriptor failures it left on develop.

### Skycoin

**`skycoin#3350`** requires Go 1.27.4. **`skycoin#3349`** adds optional block hooks to the visor for fiber chains, a way to set each block's transactions and to check each block before it is executed. **`skycoin#3351`** and **`skycoin#3352`** add a link preview card to the explorer and node pages, shown only for Skycoin on the explorer that also serves other coins.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#669`** runs CX chain calls as transactions on a Skycoin fiber chain. `cx chain node` runs a node that checks every block by replaying its CX calls, and `cx chain call`, `split`, `state` and `fiber` are the command line tools. **`skycoin-cx#670`** requires Go 1.27.4.

A day of work kept bad input from ending the process. **`skycoin-cx#654`** adds `make check-assert`, and **`skycoin-cx#655`** to **`skycoin-cx#658`** record compile errors instead of panicking in the parsers, the AST API and the build step. **`skycoin-cx#659`** compiles randomly damaged sources in a test, **`skycoin-cx#661`** turns reachable library asserts into runtime errors, and **`skycoin-cx#662`** grows a full manager inside a compile pass, where a large source file had ended cx with an assert.

**`skycoin-cx#663`** and **`skycoin-cx#664`** fix an index converted from a native call and a slice literal of an imported struct. **`skycoin-cx#666`** makes `field`, `def` and `clauses` names and not keywords, **`skycoin-cx#667`** adds the unary `^`, and **`skycoin-cx#668`** adds `f64.Bits`, `f64.OfBits` and the f32 pair.

### CX Playground for Android

skycoin-cx-playground-android is the Android CX playground and micro agents. **`skycoin-cx-playground-android#75`** and **`skycoin-cx-playground-android#76`** let the micro agents make their model requests through the app and run live on the phone through `cx-tui`, a terminal interface written in CX. **`skycoin-cx-playground-android#74`** adds the OpenRouter provider. The coding benchmark runs every agent one shot (**`skycoin-cx-playground-android#77`**), draws pass rates as N of M bars (**`skycoin-cx-playground-android#78`**), and found that all 81 failed runs of one audited run were a harness error, which **`skycoin-cx-playground-android#79`** corrects with a reference and rejudge.
