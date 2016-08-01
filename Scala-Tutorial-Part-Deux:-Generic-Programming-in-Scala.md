###The Gist
A wonderful feature of Scala is how easy the language makes it to write concise, non-repetitive, reusable code. 
By treating types as parameters, we can write code once that works in multiple cases; by treating functions as parameters, we can write general functions in which we pass the logic for the specific problem at hand as an argument.
We will see many examples.

###Parametrized datatypes
####Some datatypes can depend on other datatypes. 

* `List[A]`: we can have a list of `String`, `Int`, `Boolean`, etc. We write a generic list as `List[A]` in which `A` is can be any type. Once we treat the type as a parameter, we can try to write functions that work on all kinds of lists without caring what, specifically, those lists are lists of.
* `Option[A]`: an `Option[A]` contains either a value of type `A` or `None`. We can use it to handle failure gracefully without throwing errors.
* `Try[A]`: similar to `Option`, a `Try[A]` contains either a `Success(a)` where `a : A` or a `Failure(e)` where `e` is an error message.
* `Iterable[A]`: we can even allow for different kinds of collections (`List`, `Vector`, `Seq`, `Set`, etc.) and write functions that operate on "some kind of collection" without caring specifically which kind.

####How can we operate on a list without knowing what kind of values it contains?!
Well, if we have a list of `A`, `l : List[A]`, and a function `f : A => B`, we can apply the function `f` to every element of the list to get a list of `B`. This is called "mapping a function over a list". We do this with `l.map(f)`.

If we have a function `g : A => List[B]`, we can apply `g` to every element of `l` to get a list of lists of type `B` which we might then want to flatten into a single list of `B`. This is called `flatMap` and we do it with `l.flatMap(g)`.
Think: you have a list of sentences and you want to tokenize the words by splitting the sentences on spaces, then combine the resulting list of lists of words into a single list of words. Sounds useful, huh? If you squint at it, you'll see that this is exactly what `LATERAL VIEW EXPLODE` in Hive does: it expands each row into a table, then combines the resulting table of tables into a single table.

A generic way to say this is: for any parametrized datatype `F[_]`, if we have an `F[A]` and a function `A => B`, `map` gives us a way to apply the function "inside" the `F`. Equivalently, `map` tells us how to "lift" a function of type `A => B` to a function of type `F[A] => F[B]`. In our list example, `f : A => B` and `map(f) : List[A] => List[B]`.

The win here is that for any parametrized datatype `F[_]`, like `List`, `Option`, or `Try`, we only have to say _once_ what `map` (or `flatMap`) is, then we can use it for any `A`.

#####What should `map` be for `Option`? 

That is, how do we define, for any function `f : A => B`, a corresponding function `map(f) : Option[A] => Option[B]`?

An `Option[A]` is either `Some(a)` or `None`. What should it mean to apply our function to that? Obviously, if we have a value, we should apply our function to it and if we don't have a value, we should return `None`.
In code
```
def map[A,B](f : A => B)(inputOption : Option[A]) : Option[B] = 
  inputOption match {
    case Some(a) => Some(f(a))
    case None => None
  }
```
You can follow the types: `map` takes an `A => B` and produces an `Option[A] => Option[B]`.
Check it!

* Cut and paste the definition of `map` into the Scala REPL (using `:paste`)
* then ask for its type by typing `:t map[Int, String] _`, for example

The REPL will say
```
scala> :t map[Int,String] _
(Int => String) => (Option[Int] => Option[String])
```
You have to choose specific types, not sure why.

#####What should `flatMap` be for `Option`? 

That is, how do we define, for any function `g : A => Option[B]`, a corresponding function `flatMap(g) : Option[A] => Option[B]`?

It's not hard to see how to start: we already know how to apply `g` "inside an `Option`", so we could do that, but then we'll get an `Option[Option[B]]`?!?! How do we "flatten" an `Option` of `Option` into an `Option`? Again, pretty clear: we should flatten `Some(Some(x))` to just `Some(x)`, and anything else, anything that contains a `None`, we should flatten to `None`.
In code,
```
def flatMap[A,B](g : A => Option[B])(inputOption : Option[A]) : Option[B] = {
  val doubleOption = inputOption.map(g) // This is of type Option[Option[B]]
  doubleOption match {
    case Some(Some(x)) => Some(x)
    case _ => None
  }
}
```
Why would you _ever_ want to do this? 

Well, if you have several functions

* `g : A => Option[B]` 
* `h : B => Option[C]`
* `k : C => Option[D]` 

you can _compose_ them even though the input and output types don't quite line up! 

Now, each function might succeed or fail, but you don't have to keep saying `if Some(x): do something; else: None` every time.
You can just write

`inputOption.flatMap(g).flatMap(h).flatMap(k)`

to chain the functions together. Say goodbye to those pesky nested conditionals! You'll feel like a new humanoid!

###Higher-Order Functions
In these examples, `map` and `flatMap` are both functions that eat a function and produce another function: `map` eats an `A => B` and produces an `F[A] => F[B]`; `flatMap` eats an `A => F[B]` and produces an `F[A] => F[B]`. Functions that return other functions are called _higher order functions_. These are pretty common in functional programming. They let us write generic code that works in many different situations so we don't have to repeat ourselves. [Why Functional Programming Matters](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf) (pdf) has many great examples.

Another higher-order function that comes up a lot is `foldLeft`: it's like `reduce` in `Python` and other languages. It defines a  general way to reduce a list of values to a single value by specifying a function to use to combine the next element of the list with the running aggregate that it has computed so far. The `Left` in the name refers to the fact that it starts processing from the left, the beginning, of the list. That is, it's a recursive function which is _tail recursive_. It doesn't throw a bunch of stuff on the stack to be evaluated later, it evaluates as it goes.

###What the Func?
In big words, a parametrized datatype that implements `map` is called a _functor_.
A functor which implements `flatMap` is called a _monad_. (Technically, monads also have to implement another helper function.)
So that's all that functors and monads are.

Another seemingly big word that comes up in FP a lot is `monoid`. A monoid is just a datatype of things that can be "added up" in some way, that is, there is a way to combine two values of that type into single value of the same type. Some examples are
* `Int` is a monoid two ways: using `+` and using `*`
* `String` is a monoid using `+` (string concatenation)
* `List[A]` is a monoid (for any `A`) using `++` (list concatenation)
* `Boolean` is a monoid two ways: using `||` (logical `or`) and `&&` (logical `and`).

Given any datatype `M` which is a monoid, we can use its combining operation to reduce a collection of `M` to a single `M`.

Again, the point is just that the same pattern, having to combine values of a given type into a single value, comes up _a lot_, especially in machine learning where we aggregate various things _all the time_ to make features. (Check out Avi Bryant's talk [Add Up ALL The Things](https://www.infoq.com/presentations/abstract-algebra-analytics)). Being able to recognize these seemingly different situations as different instances of a single idea is very useful for writing easy to understand, non-repetetive, reusable code.

###Putting It All Together
Here are a few examples that show the power of monoids and higher-order functions.

Suppose we have a list of integers `l : List[Int]` and we want to

#####add up all the elements 

`val sum = l.foldLeft(0){case (accum, elem) => accum + elem}`

Let's unpack this. The first argument to `foldLeft`, `0` here, is the initial value of the accumulator: if `l` is the empty list, we return this initial value without computing anything; if `l` is not emtpy, we add the first element of `l` to this initial value and then call `foldLeft` again on the rest of the list using this updated accumulator. 

The point is that we get to say how to update the accumulator: `(accum, elem) => accum + elem`
We get to say "update the accumulator by _adding_ the next element in the list to it".
If we want to process the elements of the list some other way, we can do that!

Brian Beckman's [Kalman Folding](http://vixra.org/pdf/1606.0328v1.pdf) has a nice example of rewriting a `count` as a `fold` (and is a really cool paper).

Don't get bogged down in the definition of `foldLeft` if you don't want to, 
but if it's easier to see what it's doing in code than in words, here it is
```
def foldLeft[A,B](inputList : List[A])(accum : B)(reducer : (B,A) => B) : B = {
  inputList match {
    case List() => accum
    case (x::xs) => foldLeft(xs)(reducer(accum,x))(reducer)
  }
}
```
That is, if the list is not empty, call `foldLeft` on the rest of the list using the same `reducer` function, but now with the updated accumulator value obtained by using `reducer` to combine the previous accumulator value and the first element of the list.
Notice that, as advertised, it is indeed tail recursive.

#####multiply together all the elements

`val prod = l.foldLeft(1){case (accum, elem) => accum  * elem}`

See! If we want to multiply instead of adding, we just change how we update the accumulator!

#####count the elements 

`val count = l.foldLeft(0){case (accum, elem) => accum + 1}`

#####see if any of the elements are even 

`containsEvens = l.foldLeft(false){case (accum, elem) => accum || (elem % 2 == 0)}`

Now, suppose we have a list of strings `ls : List[String]` and we want to 

#####add up all the words

`val wordSoup = l.foldLeft(""){case (accum, elem) => accum + elem}`

This will concatenate all the words into a single string. 
We could instead, leave spaces between the words to make a sentence

`val sentence = l.foldLeft(""){case (accum, elem) => accum + " " + elem}`

We don't need a special `join` function, we can use `foldLeft` in all of these situations.