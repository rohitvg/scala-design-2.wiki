In the last lecture, we saw that besides `lists`, `sequences` and even `collections`, you can use `for` on your own types as well – you must only define `map`, `flatMap` and `withFilter` for these types.

Here we will see an example.

## Random Values

You know about random numbers:
```java
import java.util.Random

val rand = new Random
rand.nextInt()
```
**Question**: What is a systematic way to get random values for other domains, such as:
```
booleans, strings, pairs and tuples, lists, sets, trees
```

### Generators

Let’s define a `trait Generator[T]` that **generates random values** of type `T`:
```scala
trait Generator[+T] {
    def generate: T
}
```
Some instances:
```scala
// Random Integer
val integers = new Generator[Int] {
    val rand = new java.util.Random
    def generate = rand.nextInt()
}

// Random Boolean
val booleans = new Generator[Boolean] {
    def generate = integers.generate > 0
}

// Random Pairs
val pairs = new Generator[(Int, Int)] {
    def generate = (integers.generate, integers.generate)
}
```

### Streamlining

Can we avoid the `new Generator[...]` boilerplate?

Ideally we want to write:
```scala
val booleans = for (x <- integers) yield x > 0 // integers is as defined above

def pairs[T, U](t: Generator[T], u: Generator[U]) = for {
    x <- t
    y <- u
} yield (x, y)
```
Thus we will need to implement `map`, `flatMap` and `withFilter` for this.
