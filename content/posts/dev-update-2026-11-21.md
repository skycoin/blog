+++
date = "2026-11-21"
tags = ["Development", "Skywire", "Skycoin", "CX"]
title = "Skywire Development Update — November 21, 2026"
image = "img/skywire-the-next-internet.png"
image_position = "left bottom"
+++

The twenty first of November was a day for skycoin-cx, the modernized CX language with chain mode, and nothing else. The VM that runs programs from a flat image learned arrays, structs and pointers, names and errors inside the compiler became small integers and plain records, and several kinds of invalid or miscompiled programs got a clear result.

### CX

**`skycoin-cx#438`** lowers array indexes, struct fields, pointer dereferences, taking an address, `string.PrintLine` and `printf` with a literal format to the flat image, so more programs run on the new VM. **`skycoin-cx#439`** prints the call stack of a bad index, where a negative array index had ended in a Go panic, and reports every extra `printf` argument.

The compiler stopped keeping copies of names. **`skycoin-cx#440`** adds a string pool and interns package, function and struct names, **`skycoin-cx#441`** does the same for argument, label and signature names, **`skycoin-cx#442`** keys the package, function, struct and import maps by name, and **`skycoin-cx#443`** names source files by one integer. Comparing two names is now an integer comparison. **`skycoin-cx#446`** reads callback names and GL text as views of program memory.

Errors became data. **`skycoin-cx#444`** records a runtime error in the program and prints it after the run, and **`skycoin-cx#445`** records a compile error as a code, a file, a line and up to four operands, with the text built only when it is printed.

Fixes: **`skycoin-cx#447`** counts scope starts and ends per expression, where a block that began or ended with another block lost a scope push or a method call marker. **`skycoin-cx#450`** turns small invalid programs that crashed the compiler with a Go panic or stack overflow into compile errors, and **`skycoin-cx#452`** fixes `break`, `continue` and `for` loops that gave wrong results without an error. **`skycoin-cx#448`** updates the dependencies, **`skycoin-cx#449`** refreshes the language guide and compiles its examples in the tests, and **`skycoin-cx#451`** builds cx for js/wasm and runs hello world under node, since nothing checked that the playground still built.
