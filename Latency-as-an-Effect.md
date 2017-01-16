## The Four Essential Effects In Programming

|               |  One         |      Many        |
| ------------- | ------------ | ---------------- |
| Synchronous   | `T/Try[T]`   | `Iterable[T]`    |
| Asynchronous  | `Future[T]`  | `Observable[T]`  |

Here we see Latency as an Effect. Eg. Sending a data packet from one place to another place takes time. This is nothing but latency in the program that we are executing. We want to check if we can create a Monad which would make the latency visible.

Here is a Monad that handles exceptions and latency. 

```scala
import scala.concurrent._
import scala.concurrent.ExectutionContext.Implicits.global

trait Future[T] {
  def onComplete(success: T => Unit, failed: Throwable => Unit): Unit
  def onComplete(callback: Observer[T]): Unit
}

trait Observer[T] {
  def onNext(value: T): Unit
  def onError(error: Throwable): Unit
}
```