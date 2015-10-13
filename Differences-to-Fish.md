For the most part, Gol><> preserves functionality from ><>, making it relatively simple to have code which works in both. Howeveer, there are a few differences:

* Backticks escape chars in string parsing
* `@` rotates in the opposite direction, moving the third element down to the top.
* `[` and `]` operate differently, with the memory model now being a tape of stacks
* `g` on a cell that was a space in the original code pushes 32, not 0
* Unicode strings are supported
* Traversing through negative coordinates is perfectly okay.