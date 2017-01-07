Here’s an example that shows how assignments and higher-order functions can be combined in interesting ways.

# Digital circuit simulator.

Let’s start with a small description language for digital circuits. 

A digital circuit is composed of wires and of functional components. Wires transport signals that are transformed by components.

* We represent signals using booleans true and false.
* The base components (gates) are:
  * The **Inverter**, whose output is the inverse of its input.
  * The **AND Gate**, whose output is the conjunction of its inputs.
  * The **OR Gate**, whose output is the disjunction of its inputs.

Other components can be constructed by combining the base components. The components have a reaction time (or delay), i.e. their outputs don’t change immediately after a change to their inputs.

Here are the basic components and a **Half-Adder** circuit created using those:

![digital_crcuits](https://github.com/rohitvg/scala-design-2/blob/master/resources/images/digital_circuit.png)

Here is a **Full-Adder** using basic components and a half-adder:
![full_adder](https://github.com/rohitvg/scala-design-2/blob/master/resources/images/full_adder.png)

# Scala Representation

Then, we describe the elements of a digital circuit using the following Scala classes and functions.

Wires can be constructed as follows:
```scala
val a = new Wire
val b = new Wire
val c = new Wire
// or, equivalently:
val a, b, c = new Wire

// basic components
def inverter(input: Wire, output: Wire): Unit
def andGate(a1: Wire, a2: Wire, output: Wire): Unit
def orGate(o1: Wire, o2: Wire, output: Wire): Unit

// more complex components can be constructed using basic components: half-adder:
def halfAdder(a: Wire, b: Wire, s: Wire, c: Wire): Unit = {
    val d = new Wire
    val e = new Wire
    orGate(a, b, d)
    andGate(a, b, c)
    inverter(c, e)
    andGate(d, e, s)
}

// this half-adder can in turn be used to define a full-adder:
def fullAdder(a: Wire, b: Wire, cin: Wire, sum: Wire, cout: Wire): Unit = {
    val s = new Wire
    val c1 = new Wire
    val c2 = new Wire
    halfAdder(b, cin, s, c1)
    halfAdder(a, s, sum, c2)
    orGate(c1, c2, cout)
}
```

# Implementation using API for Discrete Event Simulation

Here we will see the implementation of this class and its functions that we used for representing the the digital circuits above. These implementations are based on a **simple API for discrete event simulation**.

### Discrete Event Simulation

A discrete event simulator performs **actions**, specified by the user at a given moment. An action is a function that doesn’t take any parameters and which returns `Unit`:
```scala
type Action = (() => Unit)
```
The `time` is simulated; it has nothing to with the actual time.

### Simulation trait
A concrete simulation happens inside an object that inherits from the trait `Simulation`, which has the following signature:
```scala
trait Simulation {
    /** The current simulated time */
    def currentTime: Int = ???

    /** Registers an action ‘block‘ to perform after a given delay relative to the current time */
    def afterDelay(delay: Int)(block: => Unit): Unit = ???

    /** Performs the simulation until there are no actions waiting */
    def run(): Unit = ???
}
```
So this is the base-trait that we will implement in order to implement the Gates, Wire, etc.

### Class Diagram

![Class Diagram](https://github.com/rohitvg/scala-design-2/blob/master/resources/images/class_diagram.png)

### Wire

A `Wire` should support three basic operations:

1. `getSignal: Boolean` - returns the value of the signal transported by the wire at the current simulated time. 
1. `setSignal(sig: Boolean): Unit` - modifies the value of the signal transported by the wire
1. `addAction(a: Action): Unit` - attaches the specified procedure to the *actions* of the wire. When the signal of a wire changes, certain things should happen. The things that should happen can be "installed" with a call to `addAction`

```scala
class Wire {
    private var sigVal = false // value of the current signal, returned using getSignal()
    private var actions: List[Action] = List()
    def getSignal: Boolean = sigVal
    def setSignal(s: Boolean): Unit =
        if (s != sigVal) {
            sigVal = s
            actions foreach(_())
        }
    def addAction(a: Action): Unit = {
        actions = a :: actions
        a()
    }
}
```

**Note:** To get the simulation off the ground, once we add an action we need to immediately perform it a first time, otherwise the simulation will rest in an inert state forever. 

### The state of a wire

State for a wire is modeled by two variables:
* `sigVal` - represents the current value of the signal
* `actions` - represents the actions currently attached to the wire

### The inverter

We implement the inverter by installing an action on its input wire. That way, that action would be performed each time the input wire changes. The action would produce the inverse of the input signal after a delay of `InverterDelay` units of simulated time.

```scala
def inverter(input: Wire, output: Wire): Unit = {
    def invertAction(): Unit = {
        val inputSig = input.getSignal
        afterDelay(InverterDelay) { output setSignal !inputSig }
    }
    input addAction invertAction
}
```

### The AND gate

The action of the and gate produces and AND of input signals on the output wire. This happens after a delay of `AndGateDelay` units of simulated time.

```scala
def andGate(in1: Wire, in2: Wire, output: Wire): Unit = {
    def andAction(): Unit = {
        val in1Sig = in1.getSignal
        val in2sig = in2.getSignal
        afterDelay(andGateDelay) { output setSignal (in1Sig & in2Sig) }
    }
    in1 addAction andAction
    in2 addAction andAction
}
```

###The OR gate

Similar to the AND gate.

```scala
def orGate(in1: Wire, in2: Wire, output: Wire): Unit = {
    def orAction(): Unit = {
        val in1Sig = in1.getSignal
        val in2sig = in2.getSignal
        afterDelay(orGateDelay) { output setSignal (in1Sig | in2Sig) }
    }
    in1 addAction orAction
    in2 addAction orAction
}
```
