I wanted to have a solid, language-agnostic spec so that the language can be implemented as unambiguously as possible. If there are any ambiguities, please contact me/post an issue.

## Movement

### [space]

Space is a no-op, so the IP will continue in the direction it was going. Unlike ><>, performing `g` on a cell that was originally a space in the code should push 32, not 0.

Use of `R[space]` is discouraged, since it merely pops a single element in addition to acting like `[space]`.

### <^>v

`<^>v` set the IP's direction to left, up, right or down respectively. `R` with an arrow has the same effect, plus the popping a single element.

### &#35;

`#` is a 4-way mirror that reflects the IP's current direction. For example, if the IP is moving right, it will be reflected to move left. If the IP is moving upwards, it will be reflected to move downwards.

`R#` behaviour has yet to be finalised.

### /\

`/` and `\` are mirrors which reflect the IP's current direction, via the following table

    Incoming direction        After /         After \
           >                     ^               v
           v                     <               >
           ^                     >               <
           <                     v               ^

`R/` and `R\` behaviour have yet to be finalised.

### .

`.` pops two coordinates, `y` then `x`, and teleports the IP to `(x, y)`. The IP continues moving in the same direction after the jump.

### Tt

`T` sets a teleport pad, which saves the current position and direction as a bookmark. `t` teleports to the last teleport pad saved, or `(-1, 0)` moving right if no pad has been set yet.

Use of `RT` and `Rt` are discouraged, since they merely pop a single element in addition to acting like a normal `T/t`.

### x

`x` sets the IP's direction to any of the four possible choices, with uniform distribution.

Use of `Rx` is discouraged, since it merely pops a single element in addition to acting like `x`.

## Control flow

### !

A trampoline that adds 1 to the interpreter's "skip counter", which indicates the number of instructions to skip. Note that `S` instructions are treated as a single instruction, so a single `!` may lead to skipping two chars in the codebox.

Although `!` is functionally the same as skipping the next instruction, like ><>, the reason for introducing a skip counter is to allow for the use of `R!`, which pops `n` and skips the next `n` instructions.

## Other

### "'

Toggles string parsing. Parsing continues until the same quote char is met again. The quote chars themselves are not pushed.

`` ` `` (backtick) is an escape character that can be used to escape `` ` `` itself, `n` (pushing LF ASCII 10), `r` (pushing CR ASCII 13) and the quote char itself. A use of backtick where the next char is not one of the mentioned just pushes the backtick and the char separately.

### $

Swaps two elements by popping the top two elements then placing them back down in reverse order.

### %

Pops `b, a` and pushes `a % b`. The modulo operator should always return a number from 0 to `b-1` inclusive, and never return a negative number. The operator should also work on floats, e.g. `3.3 % 0.4` should yield `0.1` (or a close floating point representation).