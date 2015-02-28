# Important details
## Skipping s-instructions

For the purposes of skipping, instructions switched with `S` count as a single two-char instruction. For example,

    !SD;

jumps past the `SD` straight into the `;`.

## Popping from an empty stack

If the program tries to pop from an empty stack, 0 will be used instead.

For example,

    Mh

outputs `-1`. This is because `M` pops `x` from the stack and pushes `x-1` — if the stack is empty, then 0 is popped and hence `-1` will be pushed.

Similarly, `@` on an empty stack pushes three zeroes.

## Escaping in string parsing

You can use backtick `` ` `` to escaping a character when using `'` or `"`. The chars which can be escaped are `` nr` `` and the quote character itself. For example:

    "`n`r`'`"```1"

results in the array

    [10 13 96 39 34 96 96 49]
     \n \r  `  '  "  `  `  1

Note that the `'` and `1` are not escaped, causing the backtick to be pushed as well.

## Newlines

Output does **not** have a trailing newline by default.

# Output

## n

Outputs the top of the stack as nums, space-separated.

Specifically, the num is outputted, but a space is pushed onto the output buffer. If the next output does not start with whitespace, then the space is printed before the new output. This means that

    321nnn;

outputs

    1 2 3

Similarly,

    321nnnao654nnn;

outputs

    1 2 3
    4 5 6

In both cases, there are no trailing spaces on the ends of any line.

For arrays, each element is outputted individually, and recursively.