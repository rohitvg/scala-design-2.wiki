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

## The Simulation Trait

All that's left is implementing the `Simulation` trait - the idea is to keep in every instance of `Simulation` an *agenda* of actions to perform. The agenda is a list of (simulated) *events*. Each event consists of an action and the time when it must be produced.

The agenda list is sorted in such a way that the actions to be performed first are in the beginning. That we, we can simply pick them off the front of the list to execute them.

```scala
trait Simulation {
    type Action = (() => Unit)
    case class Event(time: Int, action: Action)
    private type Agenda = List[Event]
    private var agenda: Agenda = List()
}
```

### Handling time
There is a private variable `curtime`, that contains the current simulation time. It can be accessed with a getter function `currentTime`.

An application of the `afterDelay(delay)(block)` method inserts the task `Event(curtime + delay, () => block)` into the agenda list at the right position.

```scala
def afterDelay(delay: Int)(block => Unit): Unit = {
    val item = Event(currentTime + delay, () => block)
    agenda = insert(agenda, item)
}

private def insert(ag: List[Event], item: Event) List[Event] = ag match {
    case first :: rest if first.time <= item.time => // '<=' is 'less than or equal to'
        first :: insert(rest, item)
    case _ =>
        item :: ag
}
```

###The event handling loop

The event loop removes successive elements from the agenda and performs the associated actions

```scala
private def loop(): Unit = agenda match {
    case first :: rest =>
        agenda = rest
        curtime = first.time
        first.action()
        loop()
    case Nil =>
}
```

###The run method
The `run` method executes the event loop after installing an initial message that signals the start of the simulation 

```scala
def run(): Unit = {
    afterDelay(0) {
        println("*** Simulation started, time = " +currentTime+" ***")
    }
    loop()
}
```

### Probes
Before we can launch the simulation, we need a way to examine the changes of the signals on the wires. To this end, we define the function probe. 

```scala
def probe(name: String, wire: Wire): Unit = {
    def probeAction(): Unit = {
        println(s"$name $currentTime value = ${wire.getSignal}")
    }
    wire addAction probeAction
}
```

`probe` is something we can add to a wire, just like a gate or another component. The action consists of printing the name of the wire, the current time, and the new signal on that wire. 

### Defining technology-dependent parameters
It's convenient to pack al delay constants into their own trait which can be mixed into a simulation.

```scala
trait Parameters {
    def InverterDelay = 2
    def AndGateDelay = 3
    def OrGateDelay = 5
}
```

### Usage

Finally, with the implementation above, we can use it using:
```scala
object test {
  println("Welcome to the Scala worksheet")       //> Welcome to the Scala worksheet
  object sim extends Circuits with Parameters
  import sim._
  val in1, in2, sum, carry = new Wire             //> in1  : week2.test.sim.Wire = week2.Gates$Wire@76f8968f
                                                  //| in2  : week2.test.sim.Wire = week2.Gates$Wire@3a64c34e
                                                  //| sum  : week2.test.sim.Wire = week2.Gates$Wire@2d5253d5
                                                  //| carry  : week2.test.sim.Wire = week2.Gates$Wire@77fddc31

  halfAdder(in1, in2, sum, carry)
  probe("sum", sum)                               //> sum 0 new-value = false
  probe("carry", carry)                           //> carry 0 new-value = false
  
  in1 setSignal true
  run()                                           //> *** simulation started, time = 0 ***
                                                  //| sum 5 new-value = true
                                                  //| sum 10 new-value = false
                                                  //| sum 10 new-value = true
          
  in2 setSignal true
  run()                                           //> *** simulation started, time = 10 ***
                                                  //| carry 13 new-value = true
                                                  //| sum 18 new-value = false
  in1 setSignal false
  run()                                           //> *** simulation started, time = 18 ***
                                                  //| carry 21 new-value = false
                                                  //| sum 26 new-value = true
         
}
```
