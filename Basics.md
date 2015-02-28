# Introduction

Golfish is based on the esoteric progamming language ><>. It's not designed to compete directly with CJam/GolfScript/Pyth — in fact, in many cases it absolutely can't. Instead, the point of Golfish is that it's (hopefully) an interesting language to program in :)

# Instruction execution
In Golfish, code consists of instructions laid out in a 2D grid. The grid extends infinitely down and to the right -- code in negative regions will not be executed. The top left of the code is `(0, 0)`.

The instruction pointer (IP) starts at `(-1, 0)`, just before the first instruction, and is initially facing rightward. On each tick, the IP moves forward one square before executing the next instruction. The grid is toroidal, and if the IP reaches the end of the code it wraps around, coming back from the opposite side.

The direction of program flow can be changed with arrows `^>v<` and mirrors `\/|_#`.

For example, the code below

    <    v
    
    ^    >

is an infinite loop as the IP moves leftward, wraps around to the `v`, moves downward, moves rightward, wraps around to the `^`, then moves upward back to the initial `<`.

# Data types

There are two main data types in Golfish:

* Nums: A mashup of int/char/float (and, to an extent, complex)
* Arrays

# Memory

Golfish operates on a stack of stacks, with the current stack being the topmost. Initially there is a single empty stack, but new stacks can be created with the `[` instruction. On the other hand, `]` removes the top stack, moving its values to the underlying stack. This allows for recursion.

Each stack has associated with it a register which can be used to store values. If the register is empty, then calling `&` pops a value from the stack and moves it to the register. If the register is non-empty, then calling `&` moves its value to the top of the stack.

Performing a pop operation on an empty stack is not an error — the value 0 will be returned instead.

Additional memory sources are also planned.