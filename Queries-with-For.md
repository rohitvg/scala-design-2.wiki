The for notation is essentially equivalent to the common operations of query languages for databases.

### Example 
Suppose that we have a database books, represented as a list of books.
```scala
case class Book(title: String, authors: List[String])

val books: List[Book] = List(
    Book(title = "Structure and Interpretation of Computer Programs",
        authors = List("Abelson, Harald", "Sussman, Gerald J.")),
    Book(title = "Introduction to Functional Programming",
        authors = List("Bird, Richard", "Wadler, Phil")),
    Book(title = "Effective Java",
        authors = List("Bloch, Joshua")),
    Book(title = "Java Puzzlers",
        authors = List("Bloch, Joshua", "Gafter, Neal")),
    Book(title = "Programming in Scala",
        authors = List("Odersky, Martin", "Spoon, Lex", "Venners, Bill")))
```
UsageL 
```scala
for (
    b <- books; 
    a <- b.authors 
    if a startsWith "Bird,"
) yield b.title
```
To find all the books which have the word "Program" in the title:
```scala
for (b <- books if b.title indexOf ”Program” >= 0)
yield b.title
