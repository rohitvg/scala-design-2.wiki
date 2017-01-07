Here’s an example that shows how assignments and higher-order functions can be combined in interesting ways.

## Digital circuit simulator.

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
### Scala Representation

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