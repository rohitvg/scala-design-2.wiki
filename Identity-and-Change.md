Assignment poses the new problem of deciding whether two expressions are "the same":

When one excludes assignments and one writes:
```scala
val x = E
val y = E
// There is no assignment/variables here, so we can also write:
val x = E
val y = x
```
(This property is usually called **referential transparency**)

But once we allow the assignment, the two formulations are different. For example:
```scala
val x = new BankAccount // BankAccount is a state object
val y = new BankAccount
```
Here x and y are not the same, even though the expression is the same. This is better understood by the property of **Operational Equivalence**.

### Operational Equivalence

`x` and `y` are **operationally equivalent** if no possible test can distinguish between them.

### Operational Equivalence Test
So to test if x and y are the same, we must
* Execute the definitions followed by an arbitrary sequence of operations that involves x and y, observing the possible outcomes:

    ```scala
    f(x, y)
    ```
* Then, execute the definitions with another sequence S’ obtained by renaming all occurrences of `y` by `x` in S

    ```scala
    f(x, x)
    ```
* If the results are different, then the expressions x and y are certainly different.