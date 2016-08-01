###What is This?
I made this list of links in July 2016 for coworkers and figured I'd put it up here in case anyone else is interested. I don't plan to maintain this list.

###Intro
I do way better trying to do things and then looking stuff up when I get confused so I recommend doing exercises (e.g. Exercism) and using the books as references over trying to work through a book from beginning to end. WARNING: Scala is a huge language and it's possible to do the same thing many different ways so it is very important to have style guidelines to stick to so we can easily understand each other's code. Twitter's Scala School is good for this.

###Setting Up a Project
See the [Scala Project Template](https://github.com/mioalter/fp-scala/tree/master/ScalaTemplate). It shows you how to set up a basic Scala project, how to use SBT, and how to write and run tests.

###Scala references on the internet

* [Exercism](http://exercism.io/) gives you exercises to work through with automatic tests to check your result.
It's great because it shows you the test suite, so it's a good introduction to writing code and tests together.
We could work through these as a team. I'm happy to have Scala Office Hours.
* [Great video](https://www.youtube.com/watch?v=NW5h8d_ZyOs) by Odersky about Spark and Scala.
* [Twitter's Scala School](https://twitter.github.io/scala_school/) starts with the basics, covers a ton, and there's a follow-up [Effective Scala](https://twitter.github.io/effectivescala/)
* [Coursera's FP in Scala track](https://www.coursera.org/specializations/scala). The exercises for these courses are good.
* [Databrick's Scala style guide](https://github.com/databricks/scala-style-guide/blob/master/README.md)
* [Intro to FP Design Patterns](https://fsharpforfunandprofit.com/fppatterns/), _fantastic_ intro, slides and video.
* [The Neophyte's Guide to Scala (blog series)](http://danielwestheide.com/scala/neophytes.html)

###Scala books
Few of these are amazing intro books.
* _Programming Scala_ by Wampler and Payne is a good reference book that doesn't assume you know any Scala.
* _Learning Spark_ is a very good and beginner-friendly intro to Spark.
* _Functional Programming in Scala_ is a very cool book about FP that happens to use Scala. 
The introductory sections are good, but it is not an intro book, so maybe read the very beginning and save the rest for later.
* _Scala By Example_ by Odersky is a nice, beginner-friendly book.
* _Scala Cookbook_ is a good reference book, you can look up how to do specific things in it and it will probably have an example. 

I wouldn't sit down and try to work through it front to back.
The other books are also worth looking in, maybe, but I haven't worked through any of them from beginning to end.

###Useful Scala Libraries
* [nscala-time](https://github.com/nscala-time/nscala-time) for dates, times, and functions on them
* [MoultingYAML](https://github.com/jcazevedo/moultingyaml), a YAML library
* [Spark](https://spark.apache.org/docs/latest/index.html) and [MLLib](https://spark.apache.org/mllib/), obviously

###Cool things
* [Best Practices for Running PySpark](https://www.youtube.com/watch?list=PL-x35fyliRwhyhPYtiR5M0zW9bGVCVM--&v=cpEOV0GhiHU&index=4&app=desktop) (video)
* [Add ALL The Things: Abstract Algebra Meets Analytics](https://www.infoq.com/presentations/abstract-algebra-analytics) (video)
* [A Scalable Particle Filter in Scala](https://darrenjw.wordpress.com/2016/07/22/a-scalable-particle-filter-in-scala/) - cool example of using FP to do ML, write a single algorithm that can run in serial and in parallel.
* [Why 3x5 is and isn't 5x3](http://underscore.io/blog/posts/2015/11/17/why-3x5-is-and-isnt-5x3.html)?
* [Learn You A Haskell for Great Good](http://learnyouahaskell.com) is a great introduction to Haskell and a lot of ideas in Scala are inspired by Haskell.
* [Underscore](http://underscore.io/blog/) has a great blog
* [Introduction to Sealed Traits](http://underscore.io/blog/posts/2015/06/02/everything-about-sealed.html)
* [The Interpreter Pattern, Revisited](https://www.youtube.com/watch?v=hmX2s3pe_qk) (video)
* [Functional Programming is Terrible](https://www.youtube.com/watch?v=hzf3hTUKk8U&feature=em-subs_digest-vrecs) (video). First half is a little technical, second half is a great explanation of what FP is about: modularity, compositionality, happiness.
* [Academese to English: Scala's Type System, Dependent Types and What It Means To You](https://www.youtube.com/watch?v=ptCvn4-lyXM) (video)
* [Don't Fear the Monad](https://www.youtube.com/watch?v=ZhuHCtR3xq8) (video)
* [Life After Monoids](https://www.youtube.com/watch?v=xO9AoZNSOH4) (video)
* [OO and FP](https://medium.com/@cscalfani/goodbye-object-oriented-programming-a59cda4c0e53#.1xdq8swyn)
* [Kalman Folding](http://vixra.org/abs/1606.0328) (i.e. Kalman Filtering as a Functional Fold) - "Functional form makes it easy to test and deploy exactly the same code because it minimizes the coupling between code and environment."