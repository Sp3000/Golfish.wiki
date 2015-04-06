_Golfish is still under development, so instructions may be modified in the future. Only implemented instructions are listed below._

Note: Arg1 is the top of the stack. Blank cells indicate same as above.

| Instr. | Arg1 | Arg2 | Arg3 | Details |
| --- | --- | --- | --- | --- |
| ! | | | | Trampoline - skip next instruction |
| " | | | | String/array parsing |
| # | | | | Mirror |
| $ | | | | Swap top 2 |
| % | Num | Num | | Modulo |
| & | | | | Stack-specific register |
| ' | | | | Escape to string/array |
| ( | Num | Num | | Less than |
| | Array | Array | | |
| | Num | Array | | Slice, `L[n:]` |
| | Array | Num | | |
| ) | Num | Num | | Greater than |
| | Array | Array | | |
| | Num | Array | | Slice, `L[:n]` |
| | Array | Num | | |
| * | Num | Num | | Multiply |
| | Num | Array | | Replicate `[1 2 3] 2 -> [1 2 3 1 2 3]` |
| | Array | Num | | |
| + | Num | Num | | Addition |
| | Array | Any | | Concatenation |
| | Any | Array | | |
| , | Num | Num | | Float division |
| - | Num | Num | | Subtraction |
| . | Num | Num | | Jump |
| / | | | | Mirror |
| 0-9 | | | | Push 0-9 respectively |
| : | | | | Duplicate |
| ; | | | | Halt |
| < | | | | Arrow |
| = | Any | Any | | Push 1 if equal else 0 |
| ? | Any | | | Conditional trampoline; execute next if truthy, else skip 1 |
| @ | | | | Rotate 3 |
| A | Num | | | Wrap top `n` in array |
| | Array | | | Unwrap array |
| B | Num | Num | | Base convert to array |
| | Array | Num | | Base convert to num |
| C | Num | | | EOF check `:0(?` with pop if negative |
| D | Num | Num | | Int division |
| G | Num | | | Range; push `[0 ... n-1]` |
| | Array | | | Array length |
| H | | | | Halt and output stack as chars |
| I | | | | Push eval input (currently only works for ints) |
| J | Num | Num | Any | Conditional jump `@?.~~` |
| K | Num | | | Copy the top n elements |
| L | | | | Read line |
| M | Num | | | Decrement (minus one) |
| N | Any | | | Not |
| P | Num | | | Increment (plus one) |
| Q | Num | Any | | Conditional leap; execute next if truthy, else skip next `n` |
| S | | | | Switch next instruction behaviour |
| T | | | | Set teleport bookmark, saving pos/dir |
| V | | | | Copy the top element and save into next char as variable |
| W | Any | | | Wrap in array |
| X | Num | Num | | Exponentiation |
| | Array | Num | | Find index in array |
| | Num | Array | | |
| Z | Any | | | Zero?; execute next if falsy, pushing condition back on `:?!` |
| [ | Num | | | Move the top `n` elements to a new stack |
| \ | | | | Mirror |
| ] | | | | Remove current stack, moving elements to underlying stack (clear stack if bottom) |
| ^ | | | | Arrow |
| _ | | | | |
| ` | | | | Escape next as num |
| a-f | | | | Push 10-15 respectively |
| g | Num | Num | | Pop `y,x` and push the instruction at `x,y` |
| h | Any | | | Output top as num, space-sep |
| i | | | | Read num from STDIN |
| k | Num | | | Copy the nth element down, 0th being top |
| l | | | | Push length of stack |
| m | | | | Push -1 |
| n | Any | | | Output as num, space-sep |
| o | Any | | | Output as ASCII char |
| p | Num | Num | Num | Pop `y,x,v` and put `v` at `x,y` |
| q | Any | | | Conditional bound; execute next if truthy, else skip 2 |
| r | | | | Reverse stack |
| t | | | | Teleport to last `T` bookmark |
| v | | | | Arrow |
| x | | | | Random direction |
| { | | | | Shift stack left |
| \| | | | | |
| } | | | | Shift stack right |
| ~ | | | | Pop and discard |
| --- | --- | --- | --- | --- |
| S% | Num | Num | | GCD |
| S+ | Array | | | Reduce + |
| S* | Array | | | Reduce * (only for array of nums) |
| S2 | | | | Push e |
| S3 | | | | Push pi |
| S? | Any | Any | | Execute next without popping if arg1 else pop and skip 1 |
| SD | Num | Num | | Divmod |
| SP | Num | | | Push 1 if probably prime else 0 |
| Sd | | | | Debug; print stack |
| Sl | Num | Num | | Logarithm |
| Sn | Any | | | Output as num with no sep |
| Sx | Num | Num | | Push random integer in range |