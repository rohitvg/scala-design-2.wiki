So far, we have worked with immutable data structures i.e. functional programming and our programs have been side effect free.

Therefore, the concept of "**time**" wasn't important: for all programs that terminate, any sequence of actions would have given the **same results**. This was also reflected in the [substitution model of computation](https://github.com/rohitvg/scala-principles-1/wiki/Substition%20Model%20(CBV,%20CBN)%20and%20Tail%20Recursion).

### Reminder: Substitution Model

Programs can be evaluated by **re-writing**:
```scala
// Given the function definition
def f(x1, ..., xn) = B; 

// the function call
f(v1, ..., vn) 
// can be written as
[v1/x1, ..., vn/xn] B   // v/x means v is replaced by x in the functionbody B
```

### Example
Say you have the following two functions iterate and square:
```scala
def iterate(n: Int, f: Int => Int, x: Int) = {
    if (n == 0) x else iterate(n-1, f, f(x))
}
def square(x: Int) = x * x

// then the call iterate(1, square, 3) gets rewritten as follows:
→ if (1 == 0) 3 else iterate(1-1, square, square(3))
→ iterate(0, square, square(3))
→ iterate(0, square, 3 * 3)
→ iterate(0, square, 9)
→ if (0 == 0) 9 else iterate(0-1, square, square(9))  // recursion
→ 9  // returned
```

### Observation
Rewriting can be done anywhere in a term, and all rewritings which terminate lead to the same solution. This is an important result of the λ-calculus, the theory behind functional programming.