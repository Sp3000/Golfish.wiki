# Important details

Here are the most important notes for Gol><> before I write a full spec for the language. Up-to-date as of 0.3.11.

## Skipping S-instructions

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

Gol><> has a large variety of memory source:

   * There is a main stack which most operators act on
   * `g/p` get and put from the codebox respectively
   * `V<char>` pops an element and saves it to variable name `<char>`
   * `&` pops and saves to register the first time and pushes from register the second time

There are also plans for additional stacks in the future.   

## Trailing newlines

Output does **not** have a trailing newline by default. However, instructions like `N` output with a trailing newline.

## Float printing

If a floating point number can be an integer, it should always be converted to an integer. As such, it should be impossible to get something like `1.0` as the output from `n`. However, `Sn` can output with trailing decimal places.

## R-repeat

`R` is an instruction that pop n and repeats the next instruction n times, somewhat like Befunge-98's `k`. For example. Specific behaviour has yet to be defined for all instructions, but here are a few examples:

* `R` with a value-pusher pushes the value n times, e.g. `4R0` pushes four zeroes).
* `123456783R+` should add an additional `[1 2 3 4 26]` to the stack
* `5R?` should simulate a behaviour like Python's `any`: 5 values are popped and if any are truthy, the next instruction is executed. `0R?` should always execute the next instruction.

The key exception is pushing strings and escaped chars, which push n times, with the repeat only triggering at the end of the string/escape.

I'll put up detailed explanations for each later, but if any are ambiguous and you'd like to know more feel free to contact me.

## D-debugging

Unlike most instructions, `D` does not count towards conditionals and trampolines like `!` or `q`. This means that something like

    !DDDDDDD2h

would output 0 (after a lot of empty lists), since the 2 is skipped by the `!`.

`D` should output as a space-separated list surrounded by `[]` brackets, followed by a newline.

## While loops

    w <cond> W <body> C

is a while-condition loop which pops the top of the stack at the `W`. If the top is zero, the IP moves downwards from the `W`. `C` continues the loop, making the IP jump back to just before the `w`, so that the condition can be checked again. There's also `B`, which breaks out of the loop, moving the IP to the `W` moving downwards.

Note that `C` is not actually necessary if the loop manages to make its way back to the `W`, where the condition is checked.

`wWC` loops can be nested. They can also simulate simple while loops relatively easily, e.g.

    wWC         A while loop which pops the top and stops if it's zero
    w:WC        A while loop which peeks the top and stops if it's zero

If no matching `w` is specified, `W <body> C` acts just like a `w:WC` loop by default. Note, however, that this type of loop doesn't nest in the condition part of a while-condition loop, as `w(WC)WC` gets interpreted as `(wWC)WC` instead.

## E for EOF check

If any of input operator hits EOF, an EOF flag is set in the interpreter. This flag can be checked for with `E`. The top of the stack is irrelevant, but will be popped when the `E` instruction is used.