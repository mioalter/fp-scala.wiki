
##Intro to Syntax and FP in Scala
* `a : A` means `a` is of type `A`
* `f : A => B` means `f` is a function of input type `A` and output type `B`
* functions must have indicated input and output types
* the last thing in a function body is what it returns (you do not need to type `return`)
* _anonymous_ or _lambda_ functions are defined using `=>`. For example
 
    ```x => x * x```

    defines the same function as
    
    ```def f(x : Int) : Int = x * x ```
    
* `val l = List(1,2,3)` defines an immutable value (in this case, a list). You can do whatever you want with `l`, but all you will ever be doing is applying a function which takes `l` as input and returns something else as output without ever changing `l`. You can't set the value of the first element of `l` to something new or later say `val l = something else`. Scala does have mutable variables, but the default is to make things immutable to make it easier to reason about what a program is doing: `l` is `l` is `l`, everywhere it appears, it didn't get turned into something else along the way so you don't have to go through line by line to figure out what `l` is on line 53 because it might not be what it was on line 21.

* a `lazy val` is like a `val`, also an immutable value, but it is _lazily_ evaluated. We'll do an example after we introduce some standard functions.


See the [Scala list api](http://www.scala-lang.org/api/current/#scala.collection.immutable.List) for all of the functions described below: `::`, `take`, `drop`, `zip(WithIndex)`, `sliding`, `map`, `filter`, `foldLeft`, `sortBy`, `head(Option)`.


* `::` is the operator that sticks an element onto a list so `x :: xs` means "the list consisting of x stuck onto the list xs"

* `take(n)` and `drop(n)` are functions which take the first `n` elements of a list and drop the first `n` elements of a list, respectively.

* `zip` is a function that takes two lists (or arrays) and pairs them up elementwise: it produces a list of tuples. `zipWithIndex` takes a list (or an array) and pairs each element with its index in the list (or array).

* `sliding(n)` moves a sliding window of length `n` across a list and breaks it into a list of lists of size `n`.

* `map` takes a list `l : List[A]` and a function `f : A => B` and applies `f` to every element of `l` to produce a list of type `List[B]`.

* `filter` takes a list `l : List[A]` and a function `f : A => Boolean` and filters out the elements on which `f` evalutes to `false`.

* `map` and `filter` are called _higher order_ functions because each of them takes a function as input (`f`) and returns a function (`map(f)` or `filter(f)`) that can eat a list and return a list.

* `fold(Left)` is a higher order function that generalizes both `map` and `filter`. It has the type

  ```foldLeft : (B, (B,A) => B) => (List[A] => B)```

    which means: it takes an initial value `z : B` and a function `f : (B,A) => B` that combines an `A` and a `B` into a new `B` and       then, given any list `l : List[A]`, goes down the list applying `f` and updating `z` until it is done.

    For example: you can sum the elements of a list of integers by doing 

    ```List(1,2,3,4,5).foldLeft(0)(_ + _)```

    so `List(1,2,3,4,5)` is the input list, `0` is the initial value, and `+` is the function that takes an `A` and a `B` and produces     a new `B` by adding them together. (Here `A` and `B` are both `Int`).
  
    You can equally well multiply the elements of a list of integers together with 
    
    `List(1,2,3,4,5).foldLeft(1)(_ * _)`.
    
    See what's going on? We just abstracted out a common pattern and figured out how to solve two similar, but different, problems at      once.

* Every type `A` has a corresponding type `Option[A]` whose possible values are `Some(a)` for every `a : A`, or `None`. So `Option` just takes a type and adds one more possible value `None`. This makes it easy to do error handling because if something fails, it can return a None value which is a legitimate value of type `Option[A]`, and you can write the logic once of how to handle success and how to handle failure without having multiply nested if...else... and without throwing an exception!

* `sortBy` takes a list `l : List[A]` and a function `f : A => O` where `O` is anything that has an ordering, and sorts the list according to that ordering. For example if `A = (Double, Int)` (say the `Double`s are scores and the `Int`s are indices), we could sort by `f : (Double, Int) => Double`, the function that projects out the second component, to sort by scores.

* `head` is a function that takes a list and returns the first element. If the list is emtpy, though, it throws an error.

* `headOption` is like `head`, but it returns an `Option` so, given a list, it returns `Some(the first element of the list)` if there is a first element and `None` if the list is empty. Again, it can handle failure without breaking.

* if we have a bunch of functions, we can compose them. For example
    
    `scores.zipWithIndex.sliding(3)`
    
    applies `zipWithIndex` to the list `scores` to make a new list of tuples,
    then applies `sliding(3)` to that list of tuples to make a list of lists of length `3`.

    It is pretty typical to chain functions together like this and this is one of the huge wins of functional programming, that we can build up complex transformations by chaining together simple ones.

* `lazy val` revisted : suppose we say `lazy val squares = List(1,2,3,4,5).map(x => x * x)`. Nothing has been evaluated, this is just a definition. If the only time we ever use `squares` is to get the first element by taking `squares.head`, our program will never compute `2 * 2`, `3 * 3`, `4 * 4`, or `5 * 5` because we never ask for them. This is what lazy evaluation means: our program evaluates only what is needed and no more. This has cool consequences: we can chain a sequence of functions together without worrying about premature optimization and often get the same performance as if we had manually made sure to only compute what we need and no more; moreover, what we want might change later and we are guaranteed never to compute more than we need. (Caveat: it's not all peaches and cream, it can get hard to reason about.)

So, the primary takeaways are
* You can learn a lot by looking at input types and output types
* composing functions makes it easy to build up complex transformations out of simple ones; having both lazy and strict evalution make this efficient
* higher order functions let us write general and reusable code by abstracting out common patterns (like applying a function to every element of a list)

