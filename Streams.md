## Collections and Combinatorial Search

We have seen [collections and combinatorial search](https://github.com/rohitvg/scala-principles-1/wiki/Combinatorial-Search-and-For-Expressions) previously.

Consider the example of finding the second prime number in a given range. 

Instead of writing recursive functions, We can do that simply by:
```scala
((1000 to 10000).filter(isPrime))(1)
```

But this has **drawbacks**:  
* It constructs all prime numbers between 1000 and 10000 in a list, but only ever looks at the first two elements of that list. 
* We can reduce the upper bound, and that would speed things up, but we might miss the second prime number all together.

**Solution: Delayed Evaluation**

Avoid computing the tail of a sequence until it is needed for the evaluation result (which might be never)
This idea is implemented in a new class, the **Stream**. Streams are similar to lists, but their **tail is evaluated only on demand**.
