Collections share a common set of general methods:

Core Methods:
* `map`
* `flatMap`
* `filter`
* `foldLeft`
* `foldRight`

### map vs flatMap
`map` works by applying a function to each element in the list. `flatMap` works applying a function that returns a sequence for each element in the list, and flattening the results into the original list.
```scala
package com.example.playground

object MapFlatMap extends App { 
  val list = List(1,2,3,4)
  val one = list.map(x => x*2)
  println(one) // List(2, 4, 6, 8)
  val two = list.flatMap(x => Vector(x*2, x*3))
  println(two) // List(2, 3, 4, 6, 6, 9, 8, 12)
}