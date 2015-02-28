_Golfish is still under development, so instructions may be modified in the future. Only implemented instructions are listed below._

Note: Arg1 is the top of the stack. Blank cells indicate same as above.

| Instr. | Arg1 | Arg2 | Arg3 | Details |
| --- | --- | --- | --- | --- |
| ! | | | | Trampoline - skip next instruction |
| " | | | | String parse - push nums as array |
| # | | | | Mirror |
| $ | | | | Swap top 2 |
| % | Num | Num | | Modulo |
| & | | | | Register |
| ' | | | | Num parse - push nums directly onto stack |
| ( | Num | Num | | Less than |
| | Array | Array | | |
| | Num | Array | | Slice, `L[:n]` |
| | Array | Num | | |
| ) | Num | Num | | Greater than |
| | Array | Array | | |
| | Num | Array | | Slice, `L[n:]` |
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
| G | Num | | | Range; push `[0 ... n-1]` |
| | Array | | | Array length |
| H | | | | Halt and output stack as chars |