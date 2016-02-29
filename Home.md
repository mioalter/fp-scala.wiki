Welcome to the fp-scala wiki!
This is a collection of links to things about FP in Scala that is in no way comprehensive.

##Libraries
* [Scalding](https://github.com/twitter/scalding) - functional MapReduce
  * [Algebird](https://github.com/twitter/algebird) - abstract algebra for Scala
  * [Summingbird](https://github.com/twitter/summingbird) - streaming MapReduce with Scala/Scalding
* [Scalaz](https://github.com/scalaz/scalaz) - functional data structures and type class instances
* [Spire](https://github.com/non/spire) - functional numerical library
* [Simulacrum](https://github.com/mpilquist/simulacrum) - eliminate boilerplate in writing typeclasses
* [Shapeless](https://github.com/milessabin/shapeless) - generic programming for Scala
* [Doobie](https://github.com/tpolecat/doobie) - purely functional JDBC

##Free Monads and The Interpreter Pattern
* [Free Monads are Simple](http://underscore.io/blog/posts/2015/04/14/free-monads-are-simple.html) by Noel Welsh
* [Drinking the Free Kool-aid](https://www.youtube.com/watch?v=T4956GI-6Lw) by David Hoyt
* [The Interpreter Pattern Revisited](https://newcircle.com/s/post/1730/the_interpreter_pattern_revisited_runar_bjarnason_video) by Runar Bjarnason 

##Abstract Algebra and Programming
* [Add ALL The Things: Abstract Algebra Meets Analytics](http://www.infoq.com/presentations/abstract-algebra-analytics) by Avi Bryant (Scalding, Algebird)
* [Life After Monoids](https://www.youtube.com/watch?v=xO9AoZNSOH4) by Tom Switzer (Spire)
  * great example of sufficient statistics: compute all the stats you want in a single pass.

##Miscellaneous FP
* [Caml Trading](https://www.youtube.com/watch?v=hKcOkWzj0_s) by Yaron Minsky, CTO of Jane Street.
  
  TL;DR
  * _Correctness_: will go broke very fast if code is wrong
  * _Agility_: requirements change and new opportunities arise, must be easy to modify/extend functionality
  * _Performance_: code must be fast because developer time is the most valuable commodity, can't just throw more hardware at the data because that costs developer time. 