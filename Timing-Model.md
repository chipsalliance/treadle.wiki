# Timing

## Timing in the execution engine.

The Treadle `ExecutionEngine` only sense of time is a current time.
That time can be advanced by a method call `advanceTime`.
Whenever advance time is called.
If there have been any changes to the inputs or
clocks known to the engine, then the engine call evaluateCircuit before advancing the time.
The current time is also used with the VCD recoding when that is enabled.

## Clocks

### Multiple Top Level Clocks

Any clock timing must be run by any controller using an instance of the `ExecutionEngine`.
The default support for this is implemented in the `TreadleTester`.
It can support as many clocks as there are top level inputs declared as `Clock`.
Whenever step is called in the tester, the time of the next Clock transition will be found and time will be incremented
to that time. And the clock will be set to 1, the time will be incremented again and the clock will be set to 0.
If multiple clocks fire at the next interval, multiple events will be returned.  

### Fractional and other derived Clocks

A clock can be created at any time in a Firrtl circuit with `asClock`.
When a clock of this type is assigned and the transition is up immediately any registers that are dependent upon it are updated.

## Combinational delay calcuation
TODO: note how this is calculated
This controls how much VCD time advances on evaluate circuit



