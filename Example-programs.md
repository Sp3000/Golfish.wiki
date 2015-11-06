(Programs using `C` or `W` are currently outdated)

## Hello World

    "!dlroW ,olleH"H

## Quine

    'r3d*H

## Print 1 to N (for loop)

    IFLPNC
     ;

## Print N to 1 (while loop)

    IW:NMC
     ;

## Print N to 6 (while cond loop)

    Iw:5)W:NMC
         ;

## Loops without C

While loop:

    :a(W~:NP
       ;

For loop:

    aFLN
     ;

Both programs print 0 to 9.

## Doubling function

    5m1AddN 6dN 7dN ;
    2*B

## Fibonacci sequence

Infinite stream:

    1:N:@+!

nth Fibonacci number:

    10IT:zq~hM}:@+{t

nth Fibonacci number using the recursive definition:

    Im1AFFh
    :3(?vM:MF$F+B
     B1~<

## Factorial

    1IRllMR*h

Using F:

    1I\h
    P*>FL

Alternatively, using recursion:

    Im1AFFh
    :1(3Q~1B:MF*B

## Printing the lowercase alphabet

    `aT:o:`z=?;Pt

## Collatz sequence

    IT:NM:Z;P3*:2%qPt6,t

e.g. `5 -> 5 16 8 4 2 1`

## Primes under 1000

    P:a3X)?;:SPq:N

Alternatively, using a for loop:

    a3X\
    SLF<NLqP
      ;

## Factorisation

    2IMWP2K$%zW~{:N:},2K$%zC
       ;CM}P{~<

## [Reading code in 8 ways to output 8 numbers](https://codegolf.stackexchange.com/questions/46932/reading-code-in-8-ways-to-output-8-numbers)

    1P3
     h 
    5P7

## FizzBuzz

    P:`d)?;:3%zcQ"zziF"4Ro$P$:5%zcQ"zzuB"4Ro$P$$zq:nao

## [Small caps converter](https://codegolf.stackexchange.com/questions/60443/s%E1%B4%8D%E1%B4%80%CA%9F%CA%9F-c%E1%B4%80%E1%B4%98%EA%9C%B1-c%E1%B4%8F%C9%B4%E1%B4%A0%E1%B4%87%CA%80%E1%B4%9B%E1%B4%87%CA%80)

    iE;:Sl:@Su=z5Q`a-1go
    ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀꜱᴛᴜᴠᴡxʏᴢ

## Sorter

    iEv:2gP$2p
    Pt>0TVC:2gRC:`}=3Q~rH

The easiest way is to use a counting sort.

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