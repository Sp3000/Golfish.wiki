Welcome to the Gol><> wiki!

[Online interpreter](https://golfish.herokuapp.com)

The official Python interpreter tries to use `sympy` where possible, so it is recommended that you install this module for more accurate results.

# News/Updates
## Plans for 0.4.2
* Change `ST` to be three char operators, added `STd/STr` for degrees/radians
* Custom classes have been made for the internal data structures (see `structures.py`), making the interpreter code a bit cleaner.
* If sympy is installed, calculations are now symbolic. To assist with this, a `-s` flag has been added to make `D` output the stack symbolically
* Some support for imaginary numbers, added `Si` to push `i`
* `Tt` will be replaced with a while true loop `T|`. `C` can still be used for continuation, and this has the added advantage of allowing `L` to be used.

## Changes in 0.4.1
* A bug concerning teleporting within `Q|` has been fixed
* The online interpreter now has a tick limit
* `[ ] S]` have been temporarily removed from documentation, since they may be changed in the near future.
* `D` outputs an additional preceeding newline if the last char output was not a newline.

## Changes in 0.4.0
* `S"` operator acts like `"`, but prints chars one at a time instead of pushing to stack. (`S'` behaviour yet to be decided).
* `k` on an empty stack pushes 0 for all index values
* `SD` pushes div first, then modulo on top
* Loop behaviour has now changed, with `W` and `F` continuing until they find a `|` not in a string once the loop is over. `|` itself acts exactly like `C`.
* `Q` has similarly changed to not needing to pop the number of chars to skip, instead the end is marked with `|` also. Use `J` for conditional jumping.
* `W` now pops and re-pushes instead of peeking, to match every other instruction
* Flag parsing in the Python interpreter is now done using `argparse`, as it should be.
* Added `]` to move an element to the closure stack, to be pushed every iteration for the next function/loop.
* `A` for function alias only pops a y value instead of both x,y coordinates.
* `L` can be used in while loops as well, and even outside of loops where it pushes the number of iterations of the last loop executed.
* `SI` has been removed, use `IEv` instead.
* `SE` has been added to push 1 if the last input lead to EOF, else 0
* Introduced `[ ] y u S]` for the stack tape, formally
* `atan2` has been moved to the back of the `ST` list
* `D` now outputs to STDOUT, and counts as an instruction for trampolines
* Added `S<` and `S>` for min/max of two elements

## Changes in 0.3.11
* Bitwise operators `S&`, `S|`, `S^`
* `wWC` is now nestable. Since `w(WC)WC` is not possible as it is interpreted as `(wWC)WC`, use `w:WC` in the condition instead.
* `SD` for divmod.
* `E` changed to check whether the last input read lead to EOF and popping, rather than checking the top of the stack.
* Trig functions now bundled into `ST`.

## Changes in 0.3.10

* `D` debug now outputs to STDERR. Additional debug information may be possible in the future depending on command line flags (e.g. `-g` for current grid)
* `I` now handles negative numbers as well, but there is no distinction between -1 and EOF.
* A while(cond) loop (experimental)