# Important details

Here are the most important notes for Gol><> before I write a full spec for the language. Up-to-date as of 0.4.0.


## Wrapping

Like ><>, the instruction pointer wraps around the code (both horizontally and vertically), so something like

    1n

would print 1s forever.

## Skipping S-instructions

For the purposes of skipping, instructions switched with `S` count as a single two-char instruction. For example,

    !SX;

jumps past the `SX` straight into the `;`.

## Popping from an empty stack

If the program tries to pop from an empty stack, 0 will be used instead.

For example,

    Mh

outputs `-1`. This is because `M` pops `x` from the stack and pushes `x-1` — if the stack is empty, then 0 is popped and hence `-1` will be pushed.

Most operations operate by popping off the stack then pushing back values (exceptions include `{}r`). For example,  `@` on an empty stack pushes three zeroes, since `@` operates by popping the top 3 values then pushing them back in the right order. 

## Escaping in string parsing

You can use backtick `` ` `` to escape a character when using `'` or `"`. The chars which can be escaped are `` nr` `` and the quote character itself. For example:

    "`n`r`'`"```1"

results in

    [10 13 96 39 34 96 96 49]
     \n \r  `  '  "  `  `  1

Note that the `'` and `1` are not escaped, causing the backtick to be pushed as well.

## Memory model

Gol><> has a large variety of memory sources:

   * There is a main stack which most operators act on. This stack is actually on a tape of stacks, which you can move along with `y/u` (left/right respectively).
   * `g/p` get and put from the codebox respectively
   * `V<char>` saves top element to variable name `<char>`
   * `&` pops and saves to register the first time and pushes from register the second time

Here's an example for `V` variables:

    5VX D XXX D ;

where the first debug outputs  `[5]` (since the top isn't popped for `V`), and the second debug outputs `[5 5 5 5]` (since three more `X`s have been pushed).

## Trailing newlines

Output does **not** have a trailing newline by default. However, instructions like `N` output with a trailing newline.

## Float printing

If a floating point number can be an integer, it should always be converted to an integer. As such, it should be impossible to get something like `1.0` as the output from `n`. However, `Sn` can output with trailing decimal places.

## R-repeat

`R` is an instruction that pop n and repeats the next instruction n times, somewhat like Befunge-98's `k`. Specific behaviour has yet to be defined for all instructions, but here are a few examples:

* `R` with a value-pusher pushes the value n times, e.g. `4R0` pushes four zeroes).
* `12345678 3R+` results in `[1 2 3 4 26]` on the stack, since the top 3 values are added.
* `5R?` should simulate a behaviour like Python's `any`: 5 values are popped and if any are truthy, the next instruction is executed. `0R?` should always execute the next instruction.

Of particular note is that `R"` pushes the next string (top of stack) number of times, since it moves the IP along as part of the instruction, with the IP being reset after each push.`0R` is special cased as moving the IP without pushing anything, to simulate string multiplication. `R'` and `` R` `` work similarly.

I'll put up detailed explanations for each later as I work them out.

## D-debugging

`D` is very useful for debugging as it prints the current stack followed by a newline.

## While loops

    w <cond> W <body> |

is a while-condition loop which pops the top of the stack at the `W`. `|` is an end marker, and is where the IP skips past if the top of the stack is 0.

`wW|` loops can be nested. They can also simulate simple while loops relatively easily, e.g.

    wW|         A while loop which pops the top and stops if it's zero
    w:W|        A while loop which peeks the top and stops if it's zero

If no matching `w` is specified, `W <body> |` acts just like a `w:W|` loop by default. Note, however, that this type of loop doesn't nest in the condition part of a while-condition loop, as `w(W|)W|` gets interpreted as `(wW|)W|` instead.

## E for EOF check

If any of input operator hits EOF, an EOF flag is set in the interpreter. This flag can be checked for with `E`. The top of the stack is irrelevant, but will be popped when the `E` instruction is used.

Note that `I` on an input like `"42"` doesn't count as hitting EOF, but the next use of `I`, which will push -1, does. On the other hand, `I` on an input like `"abcde"` *does* count as hitting EOF, since no number can be read.

## j for closure stack

Sometimes you want to use one or more elements repeatedly in each iteration of a loop/function. Gol><>'s closure stack is one way of doing this.

For example,

     IjaFL+N|;

results in the numbers `n` to `n+9` inclusive, for an input integer `n`. The way it works is like so:

     Ij            Read n and push n to the closure stack
       F   |       For loop - this makes the for loop use the
                   closure stack, pushing its elements every
                   iteration. The closure stack is then emptied
                   for the next loop/function
        L          Push loop counter. For every iteration, the
                   stack looks like [n L] here
         +N        Add and output
            ;      Terminate

## A for function alias

`A` acts like `V` in the sense that it overwrites the next character. `A` pops a single y value, to be used as the starting position of the function. For example:

    1AF

aliases `F` as a function which, when used, takes the instruction pointer to `(-1, 1)` moving rightward. The function can be returned from using `B`, or "break".

For instance,

    1AF 5F 6F 7F D;
    2*B

starts by aliasing a doubling function (`2*B`) as `F`. `F` is then applied to each of 5, 6, 7, with the `D` debug after resulting in `[10 12 14]`.

## L loop counter

For `W` and `F` loops, `L` pushes a loop counter to the stack, initially starting at 0. For instance,

    5FL3*|

leaves the stack looking like `[0 3 6 9 12]`.

When not in a loop, `L` pushes the loop counter for the last loop it exited from, i.e. the number of iterations of the last loop executed.

## Symbolic calculations

The official interpreter now uses the sympy module to perform symbolic calculations where possible, meaning that something like

    2 15,X 5X h

or `(2**(1/5))**5` results in `2` as expected, without floating point issues. If `sympy` is not installed however, floating points are used as a fallback.

The `-s` flag can be used in conjunction with `D` to view the stack symbolically, e.g. after `2 15,` the stack can be seen to contain `[2 1/5]`.