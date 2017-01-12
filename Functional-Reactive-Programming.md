### What is Functional Reactive Programming (FRP)

Imperative reactive programming is about reacting to sequences of events that happen in time.
Functional view: Take a sequence of events and aggregate it into a signal (which is a function of domain against the time value i.e. something that if its value is checked will give the state at the current time).
* A signal is a value that changes over time.
* It is represented as a function from time to the value domain.
* Instead of propagating updates to mutable state, we define new signals in terms of existing ones.

### Example: Computer Mouse Positions

This can be modeled in both Event-based and FRP approach:

**Event-based view**: Whenever the mouse moves, an event is fired.
```scala
MouseMoved(toPos: Position)
```
Ths, the function is called whenever the state changes i.e. the mouse position changes.

**FRP view**: A signal, which at any point in time represents the current mouse position.
```scala
mousePosition: Signal[Position]
```
This is a function of Position against time.

We will introduce FRP by means of of a minimal class, `frp.Signal` whose implementation is explained at the end of this module. `frp.Signal` is modelled after Scala.react, which is described in the paper _"Deprecating the Observer Pattern"_.

### Fundamental Signal Operations

There are two fundamental operations over signals:

1. Obtain the value of the signal at the current time. In our library this is expressed by () application.

    ```scala
    mousePosition() // the current mouse position - gives the value of the signal at the current time
    ```
2. Define a signal in terms of other signals. In our library, this is expressed by the Signal constructor.

    ```scala
    // Given a rectangle return if the mouse is inside the rectangle or not
    // LL = lower left, UR = upper right
    def inRectangle(LL: Position, UR: Position): Signal[Boolean] = Signal {
        val pos = mousePosition()
        (LL <= pos) && (pos <= UR)
    }
    ```

> ### Note
> The implementations of the types `Signal` and `Var` that we will see here are done in the next lecture. For now, just note the fact that `Signal` is a type to which we can assign a value by calling `apply()`. This represents a constant value Signal. `Var` is a type which extends `Signal` hence just like the signal we can also assign a value to it, but in addition we can also call an `update()` method to update the assigned value. Thus `Var` is variable-`Signal`

### Constant Signals
The Signal(...) syntax can also be used to define a signal that has always the same value:
```scala
val sig = Signal(3) // the signal that is always 3.
```

### Time-Varying Signals
How do we define a signal that varies in time?
* We can use externally defined signals, such as `mousePosition` and map over them.
* Or we can use a `Var`.

### Variable Signals
Values of type `Signal` are immutable.

But our library also defines a subclass `Var` of `Signal` for signals that can be changed.
`Var` provides an `update` operation, which allows to redefine the value of a signal from the current time on.
```scala
val sig = Var(3)
sig.update(5) // From now on, sig returns 5 instead of 3.
```

### Aside: Update Syntax
In Scala, calls to update can be written as assignments.

For instance, for an array arr when the call
```scala
arr(i) = 0
```
is translated to
```
arr.update(i, 0)
```
which calls an update method which can be thought of as follows:
```scala
class Array[T] {
    def update(idx: Int, value: T): Unit
    ...
}
```

So in general, an indexed assignment like `f(E1, ..., En) = E` is translated to `f.update(E1, ..., En, E)`.

This works also if `n = 0: f() = E` is shorthand for `f.update(E)`.

Hence `sig.update(5)` can be abbreviated to `sig() = 5`

### Signals and Variables
Signals of type Var look a bit like mutable variables, where
```scala
sig()
```
is dereferencing, and
```scala
sig() = newValue
```
is update.

But there’s a crucial difference: We can map over signals, which gives us a relation between two signals
that is maintained automatically, at all future points in time. Where as for mutabele variables, **No** such mechanism exists; we have to propagate all updates manually.

Eg.
```scala
/* Variables */
a = 2
b = 2 * a
a = a + 1
b = 2 * a // b is not automatically updated. Has to be done manually

/* Signals */
a() = 2
b() = 2 * a()
a() = 3 // b automatically updates.
```
### Example
Repeat the `BankAccount` example of last section with signals. Add a signal `balance` to `BankAccount`s.
Define a function `consolidated` which produces the sum of all balances of a given list of accounts.


Our original `BankAccount` class:
```scala
class BankAccount {
    private var balance = 0
    def deposit(amount: Int): Unit = {
        if (amount > 0) {
            balance = balance + amount
        }
    }
    def withdraw(amount: Int): Unit = {
        if (0 < amount && amount <= balance) {
            balance = balance - amount
        } else throw new Error(”insufficient funds”)
    }
}
```

How do we convert the `BankAccount` class into a source of a `Signal`:

```scala
class BankAccount {
	val balance = Var(0)  // <-----------------------------
	def deposit(amount: Int): Unit = {
		if (amount > 0) {
			val b = balance()      // pull out the value of the signal <---------
			balance() = b + amount // update the value of the signal <---------
		}
	}
	def withdraw(amount: Int): Unit = {
		if (0 < amount && amount <= balance) { 
			val b = balance()      // pull out the value of the signal <---------
			balance() = b - amount // update the value of the signal <---------
			} else throw new Error(”insufficient funds”)
		}
	}
}

// Usage:
object accounts {
	def consolidated(accts: List[BankAccount]): Signal[Int] = Signal(accts.map(_.balance().sum))
	val a = new BankAccount()
	val b = new BankAccount()
	val c = consolidated( List(a, b) )

	c()              // > res0: Int = 0
	a deposit 20
	c()              // > res0: Int = 20
	b deposit 30
	c()              // > res0: Int = 50
}
```
**Question**: What savings were possible compared to the publish/subscribe implementation?
Solution using Signals is much shorter and cleaner as there are less state updates than in the Observer Pattern solution.

### Signals and Variables (2)
Note that there’s an important difference between the variable assignment
```scala
v = v + 1
```
and the signal update
```scala
s() = s() + 1  // x
```
In the first case, the new value of `v` becomes the `old value of v` plus `1`. 

In the second, signal `s` there is no notion of **old value**. So the second expression obviously makes no sense!

### Exercise:

Consider the two code fragments below
```scala
// (1)
val num = Var(1) 
val twice = Signal(num() * 2) 
num() = 2
// (2) 
var num = Var(1) 
val twice = Signal(num() * 2) 
num = Var(2)
```
Do they yield the same final value for twice()? Yes or No?

NO:

In the first case we have the `num` signal, which is constant 1. And the `twice` signal, which is constant 2. Then at some point, I change `num` to 2 and `twice` will consequently jump to 4. 

In the second case we have `num` equals `Var(1)`. And `twice` is 2. But what I do now is I define a new signal, `num`, and assign it to the variable. So after this point here, `num` in fact is, points to a new signal that is has the value 2. Whereas the `twice` signal, in fact, would still depend on first signal, so it would stay 2 forever.
