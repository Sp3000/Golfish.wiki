Note: Some examples on this page may be outdated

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

## Truth machine

    IZh1n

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
    :2(?BM:MF$F+B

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

    `e2RFL5%zR"zzuB"L3%zR"zziF"lQlRoaoC|LN|;

## [Small caps converter](https://codegolf.stackexchange.com/questions/60443/s%E1%B4%8D%E1%B4%80%CA%9F%CA%9F-c%E1%B4%80%E1%B4%98%EA%9C%B1-c%E1%B4%8F%C9%B4%E1%B4%A0%E1%B4%87%CA%80%E1%B4%9B%E1%B4%87%CA%80)

    iE;:Sl:@Su=zQ`a-1g|o
    ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀꜱᴛᴜᴠᴡxʏᴢ

## Sorter for printable ASCII

    iEv:2gP$2p
    rH>ff*FL2gRL|

The easiest way is to use a counting sort.

## [FEN string score](https://codegolf.stackexchange.com/questions/61510/evaluating-the-score-based-from-a-chess-fen-string)

    "QRBNP"133595F{2K3pSl&m*&3p|TiEh3g+t

## Dropsort

    I:NTIE;2K)q~t!

## Standard deviation

    IE!tlS]l&lR+&,[jlF-:*}|l&lR+&,12,Xh

Uses the `1/N` definition. Input as a list of numbers.

## [JARVIS](http://codegolf.stackexchange.com/q/60718/21487)

    I:Nw:9)WWaSD$|PlMF$:q*C+P|:N|;

## [Parenthefiable binary numbers](http://codegolf.stackexchange.com/q/63999/21487)

    IW2SDm$X@+:}m)?|=h

Jumping over end markers, mmm. It's a golfier way of breaking from the end of a loop.

## [Phi not pi](http://codegolf.stackexchange.com/q/63710/21487)

    IFLPSPz+|M:jFLS%1=+|h

## [Lucas/Fibonacci checker](https://codegolf.stackexchange.com/questions/64476/trump-needs-your-help-to-stop-the-starman)

    IVN~211Aff&12f&P2*+.
    NF:2k+|lFN=}|lR+B
    H"ippiP"
    H"sseN"
    H"sacuL"
    H"sivarT"

## [Very Simple Grid Marks](http://codegolf.stackexchange.com/q/65168/21487)

    IR0PIjIFF}:n|ao|;

## [N Slab Slanted Slash Cake](https://codegolf.stackexchange.com/questions/65229/n-slab-slanted-slash-cake)

    IVXFaLPR"/ "~`\aLPR"/ "`/|X2*PR~XR"\/"H

## [Cover up zeroes in a list](http://codegolf.stackexchange.com/q/65770/21487)

    IE;:Z~:N

## [nth Hilbert prime](https://codegolf.stackexchange.com/questions/65895/hilbert-primes-golf)

    5IF1wW4+::j4,2-1$FLP4*P%*|z||h

## [Pythagoras' other leg](http://codegolf.stackexchange.com/q/65889/21487)

    I:2X2RF:LSTh1%zqLN|;

## [Converging sums of a fractal sequence](Converging Sums of a Fractal Sequence)

    1AF2AGIFh
    :zqzB:G$MF+B
    :2S,$2%qG!FB

## [Product over an inclusive range](https://codegolf.stackexchange.com/questions/66202/product-over-a-range)

    I:I$-F:P|lMR*h

## [n-bonacci](https://codegolf.stackexchange.com/questions/70476/print-the-n-bonacci-sequence)

    IVnR1IF{nKNnMR+|;