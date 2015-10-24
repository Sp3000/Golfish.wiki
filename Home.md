Welcome to the Gol><> wiki!

[Online interpreter](https://golfish.herokuapp.com)

# News/Updates
## Coming in 0.3.11
* Bitwise operators `S&`, `S|`, `S^`
* A fix for the ambiguous grammar formed by `wWC` and `WC` loops (hopefully)

## Changes in 0.3.10

* `D` debug now outputs to STDERR. Additional debug information may be possible in the future depending on command line flags (e.g. `-g` for current grid)
* `I` now handles negative numbers as well, but there is no distinction between -1 and EOF.
* A while(cond) loop (experimental)