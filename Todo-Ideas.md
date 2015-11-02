* Instructions I'm still working out:
    * `D` - should it print to STDOUT? Is its behaviour with trampolines okay? Should it be used for grid printing (with the flag)?
   * `wW` loop - where to move downwards from
   * `T` - how to make `T` nestable
   * `s` - surely there's a better way

* Stack tape/Argument stack?
* Sort-by operator
* `R` chaining - not necessarily useful, but the behaviour should be fixed for consistency.
* Libraries, e.g. time
   * Time: `[push sec, push min, push hr, push day, push mon, push yr, push day of year (out of 365/366), push weekday (0 is Monday, 6 is Sunday), push seconds since epoch as float (time.time), sleep, start timer, current timer]`