+++
date = "2026-12-18"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 18, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The eighteenth of December released [v1.3.133](https://github.com/skycoin/skywire/releases/tag/v1.3.133) and Skywire Mobile 0.0.16. The VPN reconnects by itself after the network drops, the chat page fits a phone, and Skywire Mobile shows the folders of other visors in the phone's Files app. CX programs in the browser can now reach the page itself, and CX can call the Go standard library.

### Skywire: VPN

**`6712`** by mrpalide makes the VPN client dial again after its connection dropped, until the user stops it. A session that died ended without an error, so the client took it for a normal stop. It did not reconnect, and it removed the tunnel even with the killswitch on, so traffic left over the normal network. Turning Wi-Fi off and on was enough to cause it on a phone.

With the killswitch on, the tunnel now stays and blocks traffic until the connection is back. The code is shared, so desktop clients gain this too.

### Skywire: Skywire Mobile

**`6709`** shows pty fs mounts in the Files app and in the file picker of other apps, with a new screen to add remote folders. mrpalide tested it on a phone against a desktop visor, with browsing, copying both ways, renaming and deleting.

**`6461`** brings the group features of the desktop chat to the app. Groups show pinned messages, admins set member permissions and slow mode and can delete a message for everyone, and lines from the Telegram bridge show the name of their sender. Links can be tapped, and the sender's name opens a profile. SkyDEX messages from the market are shown in the language of the app, and there is now a build for 32-bit ARM devices.

**`6714`** adds the notes for version 0.0.16, and **`6717`** fixes its F-Droid build.

### Skywire: Skychat

**`6711`** fits the open chat to a phone. On a screen 360 pixels wide the header had wrapped the peer's key into 14 lines, and the message box was one character wide. The key now stays on one line that scrolls, and the extra buttons of the message box open in a row above it.

**`6716`** makes the QR scanner work in desktop browsers. Most of them cannot decode a QR code, so the page now sends the camera frame to the visor, which does. **`6718`** leaves that decoder out of Skywire Mobile, which has its own.

**`6715`** translates call records such as "Unanswered call" in messages, previews and search results.

### Skywire: Other

**`6707`** and **`6708`** color the visor's log in a `skywire sh` window tab, where whole logs had been plain. **`6719`** fixes a text size that jumped in the full Android app after it came back from the background, when a finger of an earlier pinch was still counted as down.

**`6678`** gives phones the default survey whitelist, so that faults on them can be diagnosed. The hourly refresh also no longer replaces a list that the operator wrote. **`6710`** fixes a test and **`6713`** adds the changelog.

### Packaging

The AUR packages `skywire` and `skywire-bin` went to version 1.3.133.

### CX: Go Standard Library

**`skycoin-cx#885`** adds a generator that binds packages of the Go standard library for CX, such as `gostrings.ToUpper` and `gomath.Hypot`. It began with 261 functions. Every package has a test whose expected output comes from the same calls made in Go.

**`skycoin-cx#888`** adds lists of strings, which brings Split, Fields and Join. **`skycoin-cx#889`** lets a CX program hold a Go object, such as a string builder or a time, and call its methods, for 386 functions in all. **`skycoin-cx#886`** and **`skycoin-cx#887`** fix the checks, the latter by comparing with Go on the same machine, since arm64 rounds one digit differently.

### CX: Browser and Graphics

**`skycoin-cx#884`** adds `sys/js`, with which a CX program in a browser can read properties, call methods, and use callbacks, promises and animation frames of the page. It is off unless the program is run with `--enable=js`.

**`skycoin-cx#881`** draws text with `sys/gltext` in the browser, **`skycoin-cx#879`** adds the scroll wheel, touch and pen, and **`skycoin-cx#883`** draws many copies of a shape in one call. **`skycoin-cx#877`** uploads slices of any type to the graphics card, and **`skycoin-cx#898`** can switch a vertex attribute off.

**`skycoin-cx-playground#24`** adds examples that use the microphone and the camera, and a first CX version of chaosrack, a set of strange attractors with knobs. **`skycoin-cx-playground#26`** to **`skycoin-cx-playground#29`** give it more models and controls, and **`skycoin-cx-playground#25`** keeps tests that need a graphics card out of CI.

### CX: Language

**`skycoin-cx#878`** adds exp, tan, atan, atan2, tanh and floor, and **`skycoin-cx#892`** runs the float math on the fast vm, where one call to `f32.sin` had sent the whole program to the old loop. **`skycoin-cx#893`** adds a benchmark for it and makes the old loop 10 to 15 percent faster there.

**`skycoin-cx#896`** reports all compile errors at once, also those in the values of globals. **`skycoin-cx#897`** no longer calls a global unused when the expression that uses it failed to compile. **`skycoin-cx#880`** and **`skycoin-cx#894`** update test records, and **`skycoin-cx#890`** and **`skycoin-cx#891`** bring the documentation up to date.
