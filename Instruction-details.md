I wanted to have a solid, language-agnostic spec so that the language can be implemented as unambiguously as possible. If there are any ambiguities, please contact me/post an issue.

## Movement

### [space]

Space is a no-op, so the IP will continue in the direction it was going. Unlike ><>, performing `g` on a cell that was originally a space in the code should push 32, not 0.

`R[space]` has no effect, aside from popping a single element.

### <^>v

`<^>v` set the IP's direction to left, up, right or down respectively. `R` with an arrow has the same effect, plus the popping a single element.

### &#35;

`#` is a 4-way mirror that reflects the IP's current direction. For example, if the IP is moving right, it will be reflected to move left. If the IP is moving upwards, it will be reflected to move downwards.

`R#` pops `n` and does the appropriate reflections `n` times on the IP. As such, an even `n` merely reflects an even number of times, leaving the IP unchanged. This allows `R#` to act as a sort of diode.

## Other

### !

A trampoline that skips the next instruction. Note that `S` instructions are treated as a single instruction, so this made lead to skipping two chars.

### "'

Toggles string parsing. Parsing continues until the same quote char is met again. The quote chars themselves are not pushed.

`` ` `` (backtick) is an escape character that can be used to escape `` ` `` itself, `n` (pushing LF ASCII 10), `r` (pushing CR ASCII 13) and the quote char itself. A use of backtick where the next char is not one of the mentioned just pushes the backtick and the char separately.

### $

Swaps two elements by popping the top two elements then placing them back down in reverse order.

### %

Pops `b, a` and pushes `a % b`. The modulo operator should act like Python's, returning a number from 0 to `b` exclusive. The operator should also work on floats.