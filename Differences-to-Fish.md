For the most part, Gol><> preserves functionality from ><>, making it relatively simple to have code which works in both. However, there are a few differences:

* Backticks escape chars in string parsing
* `@` rotates in the opposite direction, moving the third element down to the top.
* `[` and `]` will be changed
* `_` and `|` are currently unimplemented. It has not yet been decided whether they will return as mirrors, or as different operators.
* `g` on a cell that was a space in the original code pushes 32, not 0
* Unicode strings are supported
* Traversing through negative coordinates is perfectly okay.