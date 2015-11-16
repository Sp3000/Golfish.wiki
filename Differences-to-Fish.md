For the most part, Gol><> preserves functionality from ><>, making it relatively simple to have code which works in both. However, there are a few differences:

* Backticks escape chars in string parsing
* `@` rotates in the opposite direction, moving the third element down to the top.
* `_|`, which are rarely used in ><>, are now different operators.
* Gol><> operates on a stack tape, as opposed to the stack stack which ><> uses. `[]` still do similar things to their ><> versions, but are the other way around (i.e. `]` is the one that pops in Gol><>, not `[`).
* `g` on a cell that was a space in the original code pushes 32, not 0
* Unicode strings are supported
* Traversing through negative coordinates is perfectly okay.
* Calculations are represented symbolically internally where possible, rather than using floating point