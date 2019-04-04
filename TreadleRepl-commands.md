## TreadleRepl commands
| command | description |
| ------- | ----------- |
| load fileName | load/replace the current firrtl file |
| script fileName | load a script from a text file |
| run [linesToRun&#124;all&#124;list&#124;reset] | run loaded script |
| vcd [run&#124;list&#124;test&#124;help] | control vcd input file |
| record-vcd [<fileName<]&#124;[done] | treadle.vcd loaded script |
| symbol regex | show symbol information |
| poke inputSymbol value | set an input port to the given integer value |
| force symbol value | hold a wire to value (use value clear to clear forced wire) |
| rpoke regex value | poke value into portSymbols that match regex |
| peek symbol [offset] | show the current value of the signal |
| rpeek regex | show the current value of symbols matching the regex |
| randomize | randomize all symbols except reset) |
| reset [numberOfSteps] | assert reset (if present) for numberOfSteps (default 1) |
| reset [b&#124;d&#124;x&#124;h] | Set the output radix to binary, decimal, or hex |
| step [numberOfSteps] | cycle the clock numberOfSteps (default 1) times, and show state |
| waitfor symbol value [maxNumberOfSteps] | wait for particular value (default 1) of symbol, up to maxNumberOfSteps (default 100) |
| depend [childrenOf&#124;parentsOf] signal [depth] &#124; depend compare symbol1 symbol2 | show dependency relationship to symbol or between two symbols |
| show [state&#124;inputs&#124;outputs&#124;firrtl&#124;lofirrtl] | show useful things |
| display symbol[, symbol, ...] | show computation of symbols |
| info | show information about the circuit |
| verbose [true&#124;false&#124;toggle] | set evaluator verbose mode (default toggle) during dependency evaluation |
| snapshot | save state of engine |
| restore | restore state of engine from snapshot file |
| waves symbolName ... | generate wavedrom json for viewing waveforms |
| history [pattern] | show command history, with optional regex pattern |
| help | show available commands |
| quit | exit the engine |