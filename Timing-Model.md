# Timing

The Treadle Execution Engine only sense of time is a current time.
That time can be advanced by a method call `advanceTime`.
Whenever advance time is called.
If there have been any changes to the inputs or
clocks known to the engine, then the engine call evaluateCircuit before advancing the time.
The current time is also used with the VCD recoding when that is enabled.
