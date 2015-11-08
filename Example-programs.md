(Examples being updated for 0.4.0)

## Hello World

    "!dlroW ,olleH"H

## Quine

    'r3d*H

## Print 1 to N (for loop)

    IFLPN|;

## Print N to 1 (while loop)

    IW:NM|;

## Print N to 6 (while cond loop)

    Iw:5)W:NM|;

## Doubling function

    1Ad 5dN 6dN 7dN ;
    2*B

## Fibonacci sequence

Infinite stream:

    1:N:@+!

nth Fibonacci number (input 0 gives 0):

    10IT:zq~hM}:@+{t

nth Fibonacci number using the recursive definition (input 0 gives 1):

    1AFIFh
    :2(?vM:MF$F+B
     B1~<

## Factorial

    1IRllMR*h

Using F:

    1IFLP*|h

Alternatively, using recursion:

    I1AFFh
    :1(qPB:MF*B

## Printing the lowercase alphabet

    `aT:o:`z=?;Pt

Alternatively, with a for loop:

    asFL`a+o|;

## Collatz sequence

    Iw:MW:N3*:2%qPC6,|h

e.g. `5 -> 5 16 8 4 2 1` (with newlines instead of spaces)

## Primes under 1000

    a3XFLSPqLN|;

## Factorise N

    I2wmkMW2K%qPC:N:},{|;

## FizzBuzz

    `e2RFL3%zQS"Fizz"P|L5%zQS"Buzz"P|Q~aoC|LN|;

## [Small caps converter](https://codegolf.stackexchange.com/questions/60443/s%E1%B4%8D%E1%B4%80%CA%9F%CA%9F-c%E1%B4%80%E1%B4%98%EA%9C%B1-c%E1%B4%8F%C9%B4%E1%B4%A0%E1%B4%87%CA%80%E1%B4%9B%E1%B4%87%CA%80)

    iE;:Sl:@Su=zQ`a-1g|o
    ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀꜱᴛᴜᴠᴡxʏᴢ

## Sorter for printable ASCII

    iEv:2gP$2p
    rH>ff*FL2gRL|

The easiest way is to use a counting sort.

---

Programs below this line have not yet been updated.

## [JARVIS](http://codegolf.stackexchange.com/q/60718/21487)

    I:N:a(?;T:a(m1J:a%$aS,t
    1T&lZv :?vP&+t
    .!00&<t*&<>

## Standard deviation

    SI
    C>lVx0$F$:}+
    Fx~mV,x<C}*:-m
    \xR+x,12,Xh

Uses the `1/N` definition. Input as a list of numbers.

## [FEN string score](https://codegolf.stackexchange.com/questions/61510/evaluating-the-score-based-from-a-chess-fen-string)

    "QRBNP"\
    F595331/Cp3&*m&lSp3K2{
    >iEh3g+

## Dropsort

    I:N\!
    2IS/!~q)K
     ;