Black boxes are a way of extending the functionality of the Chisel/Firrtl circuit. Treadle is not able to execute the verilog contained in Chisel black boxes, so instead it provides a mechanism by which the developer can implement arbitrary logic in Scala.  The Treadle ScalaBlackBox API is a work in progress.

## Goals
1. Allow user to implement arbitrary logic in Scala
1. Provide blackbox information on the sizes and types of it's inputs
    1. This cannot be determined from the instance name alone
1. Allow the users to specify dependencies between inputs and output
    1. The default is that all outputs depend on all inputs
1. Notify blackbox when an input is updated
1. Notify blackbox when an input clock is updated
    1. Include whether the value represents a state transition

## The Treadle Black Box API
A developer wishing to create a treadle blackbox must extend [ScalaBlackBox](https://github.com/freechipsproject/treadle/blob/master/src/main/scala/treadle/ScalaBlackBox.scala). A *ScalaBlackBoxFactory* must also be created, this factory is what creates instance of the black box for execution.
