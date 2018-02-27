# Differences with the Firrtl Interpreter
* Treadle is compiles the Firrtl AST into a more easily executable form
* Treadle offers multi-clock support
* Treadle has improved support BlackBoxes
  * Implementation of clock behavior in BlackBox is correct
  * Treadle supports access to BlackBox parameters
* Treadle does not support Interpreter's poison (uninitialized value) system.
