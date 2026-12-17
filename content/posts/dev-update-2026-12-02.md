+++
date = "2026-12-02"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — December 2, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The second of December put the CX language tools into the Skywire binary as `skywire cx` and added a private channel kind to Skychat. Skywire, Skycoin and the CX repositories moved off three retired forks to the upstream libraries. skycoin-cx had one of its busiest days, with a shell, a design for the execution environment and many more programs running on the VM.

### Skywire

**`6449`** adds the CX language tools of skycoin-cx as `skywire cx`, mounted the same way as `skywire skycoin`. The browser build gets a stub, since CX added 1.9 MB gzipped to the wasm visor, and natively it adds 4.8 MB stripped. Skywire does not embed the CX cores, and `skywire cx cores` builds them into the user cache for `skywire cx build`. A new `make check-mirror` fails when the root `skywire.go` differs from its source.

**`6442`** adds the private channel group kind, with admin approved joins and encrypted messages like a private group, and admins only posting and admin served history like a channel. Before, the only way was a private group with read only on, which an admin could switch off. Older builds reject the new kind in an invite link, and an admin must not run an older build, which would treat the group as open.

**`6446`** lists a sub-hypervisor's visors on the rewards, resources and uptime pages. **`6438`** adds `--white-heads` to `util cloud`.

For dependencies, **`6443`** uses upstream `mvdan.cc/sh` instead of a fork, **`6445`** uses upstream kcp-go and coloredcobra, and **`6444`** takes the dtls fork with upstream handshake hardening. **`6450`** and **`6451`** pinned kcp-go for the TinyGo build and then went back to the fork. **`6447`** tidies go.sum and **`6448`** rebuilds the committed netview module. **`6439`** added a guide to the CX micro agents and **`6440`** removed it again, since it was added by mistake.

### Skycoin

**`skycoin#3358`** uses upstream coloredcobra and **`skycoin#3359`** tidies go.sum.

### CX

skycoin-cx is the modernized CX language, with chain mode. **`skycoin-cx#687`** adds `cxshell`, a deterministic shell inside the executor, and **`skycoin-cx#692`** gives the same output on macOS and Windows. **`skycoin-cx#689`** adds the design of the CX execution environment. Every host action, such as files, network, processes, the shell, the terminal, the clock and randomness, becomes a typed command that a provider runs, and a hash chained record of the commands replays a run without the host. **`skycoin-cx#695`** adds the command encoding and the record, **`skycoin-cx#703`** runs the file operations as host commands, and **`skycoin-cx#725`** adds `cx --trace`. **`skycoin-cx#697`** and **`skycoin-cx#707`** add the requirements lists, and **`skycoin-cx#699`** classifies the built-in packages as system or utility.

More programs run on the VM, such as append, len, slice indexes and escaped locals (**`skycoin-cx#713`**), strs, sprintf and printf `%v` (**`skycoin-cx#715`**), the string library calls of the agents (**`skycoin-cx#718`**), and the CX agents themselves (**`skycoin-cx#721`**). **`skycoin-cx#714`** starts the heap after the data in every program, **`skycoin-cx#712`** checks record sizes at build time, and **`skycoin-cx#716`** fixes a cortex-m-qemu crash after **`skycoin-cx#715`**. **`skycoin-cx#719`** keeps the inner slices of nested slices alive, and **`skycoin-cx#711`** decodes atomic operands directly in the old loop. **`skycoin-cx#708`** checks the native stack in place of the call depth, and **`skycoin-cx#710`** makes that check opt in.

The language gained const declarations (**`skycoin-cx#686`**), the and-not assignment `&^=` (**`skycoin-cx#685`**), a compile time `#if` (**`skycoin-cx#701`**) and typed results for compound assignments (**`skycoin-cx#684`**). **`skycoin-cx#706`** runs chain programs of several packages, and **`skycoin-cx#702`** posts no arrival for a closed socket.

The build changed too. **`skycoin-cx#728`** builds cx from the repository root, **`skycoin-cx#729`** ships one cx that carries its build cores, and **`skycoin-cx#731`** gives cobra help like Skywire with the version taken from the build info. **`skycoin-cx#693`** checks that release builds are reproducible, **`skycoin-cx#720`** adds `cx.wasm` and the wasm cores to the release, and **`skycoin-cx#722`** lists only new entries in the release notes. **`skycoin-cx#691`** moves the fiber chain node to its own repository, **`skycoin-cx-fiber`**, whose first four pull requests rename its chain sources, build against skycoin-cx and drop the retired forks. **`skycoin-cx#733`** and **`skycoin-cx#736`** use upstream `mvdan.cc/sh`, coloredcobra and u-root, and **`skycoin-cx-playground#9`** and **`skycoin-cx-playground#10`** do the same in the playground. **`skycoin-cx#690`**, **`skycoin-cx#694`**, **`skycoin-cx#696`**, **`skycoin-cx#700`**, **`skycoin-cx#705`**, **`skycoin-cx#709`**, **`skycoin-cx#717`**, **`skycoin-cx#723`**, **`skycoin-cx#730`**, **`skycoin-cx#732`**, **`skycoin-cx#734`**, **`skycoin-cx#735`**, **`skycoin-cx#737`** and **`skycoin-cx#738`** are cleanups, test records and fixes after these.

**`skywire-cx#11`** uses `const`, `&^=` and a compound assignment of `len`, and **`skywire-cx#12`** and **`skywire-cx#13`** make its CI build cx from skycoin-cx.

### CX Playground for Android

**`skycoin-cx-playground-android#85`** diagnoses every failed error type run and fixes the prompts, **`skycoin-cx-playground-android#86`** adds reply limit and reasoning options with qwen3.8-27b reruns, and **`skycoin-cx-playground-android#87`** adds a plain text guide to the micro agents. **`skycoin-cx-playground-android#88`** marks the JSON and hot path string sites in the agents.
