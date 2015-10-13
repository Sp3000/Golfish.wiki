# Important details
## Skipping s-instructions

For the purposes of skipping, instructions switched with `S` count as a single two-char instruction. For example,

    !SX;

jumps past the `SX` straight into the `;`.

## Popping from an empty stack

If the program tries to pop from an empty stack, 0 will be used instead.

For example,

    Mh

outputs `-1`. This is because `M` pops `x` from the stack and pushes `x-1` — if the stack is empty, then 0 is popped and hence `-1` will be pushed.

Similarly, `@` on an empty stack pushes three zeroes.

## Escaping in string parsing

You can use backtick `` ` `` to escape a character when using `'` or `"`. The chars which can be escaped are `` nr` `` and the quote character itself. For example:

    "`n`r`'`"```1"

results in the array

    [10 13 96 39 34 96 96 49]
     \n \r  `  '  "  `  `  1

Note that the `'` and `1` are not escaped, causing the backtick to be pushed as well.

## Memory model

The memory model is a tape of stacks. `[]` can be used to navigate the tape, pop n then moving left/right on the tape, taking the top n elements with it.

## Trailing newlines

Output does **not** have a trailing newline by default.

## Float printing

If a floating point number can be an integer, it should always be converted to an integer. As such, it should be impossible to get something like `1.0` as the output from `n`.

## R-repeat

`R` is an instruction that pop n and repeats the next instruction n times, somewhat like Befunge-98's `k`. For example. Specific behaviour has yet to be defined for all instructions, but here are a few examples:

* `R` with a value-pusher pushes the value n times, e.g. `4R0` pushes four zeroes)
* `"'` are quotes which toggle string parsing. As such, `5R"H` should print `H5R`, but `4R"H` should print nothing
* `123456783R` should add an additional `[1 2 3 4 26]` to the stack
* `5R?` should simulate a behaviour like Python's `all`: 5 values are popped and if any are truthy, the next instruction is executed. `0R?` should always execute the next instruction.
* Halt-and-print instructions should only print once, since the program's already halted after the first iteration.

I'll put up detailed explanations for each later, but if any are ambiguous and you'd like to know more feel free to contact me.

## D-debugging

Unlike most instructions, `D` does not count towards conditionals and trampolines like `!` or `q`. This means that something like

    !DDDDDDD2h

would output 0 (after a lot of empty lists), since the 2 is skipped by the `!`.

`D` should output as a space-separated list surrounded by `[]` brackets, followed by a newline.