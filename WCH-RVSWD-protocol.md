## Intro
`RVSWD` is the name of the proprietary two-wire debug interface on WCH's RISC-V MCU. Similar to ARM's `SWD` interface, `RWSWD` has two wires named `SWDIO` and `SWCLK` respectively, but the protocol is not compatible.

## Basics
This protocol has some characteristics of I2C. Specifically:
 * `SWCLK` and `SWDIO` are high when there's no transaction. 
 * `SWDIO` changing to low while `SWCLK` is high marks a START condition. 
 * `SWDIO` changing to high while `SWCLK` is high marks a STOP condition. 
 * `SWDIO` should change only when `SWCLK` is low during transaction. 
 * When `SWCLK` is high, a bit is interpreted as 1 if `SWDIO` is high, interpreted 0 if `SWDIO` is low.