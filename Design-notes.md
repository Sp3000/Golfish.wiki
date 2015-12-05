* Instructions I'm still working out:
   * `W` loop - the `w(W|)W|` vs `(wW|)W|` ambiguity
   * `T` - how to make `T` nestable (or rather, is it necessary to do so?)
   * `s` - surely there's a better way

* Sort-by operator
* Setwise operators
* `R` chaining - not necessarily useful, but the behaviour should be fixed for consistency.
* Libraries, e.g.
   * Time: `[push sec, push min, push hr, push day, push mon, push yr, push day of year (Jan 1 is 0), push weekday (0 is Monday, 6 is Sunday), push seconds since epoch as float (time.time), sleep, start timer, current timer]`
   * More maths functions
* Complex numbers?
* Command line arguments?
* Operator for `:@` or `:@@`?
* `j` for `wW` loops should push at the `w`?
* Revamp `Tt` into `T|`
* Make `W|` pop condition at end?
* `Q ... _ ... |` for ternary?

## Construct notes

Here are some common constructs that can already be done in some way, but may/may not need builtins.

### Map over stack (+4)

    lF (body) }|

### Filter stack by condition (+7)

    lF (cond) q}C~|

e.g. filter for primes:

    lF:SPq}C~|

### Square root (+4)

    12,X

### Random int from 0 to n-1 (+5)

    Sx*S(

### Convert to binary (+6)

    W2SD$|

### Convert from binary (+7)

    lMF2*+|

### String index (+3-5 in most cases)

    I1gH
    abcdefgh