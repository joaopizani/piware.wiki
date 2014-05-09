## Queue

  * [The view from the left - Conor McBride](http://strictlypositive.org/view.ps.gz)
  * ~~Beating the Productivity Checker - Nils Andersson~~
  * ~~Names for Free - Jean-Philippe Bernardy~~
  * ~~Abstract Syntax Graphs for DSLs - Bruno Oliveira~~
  * ~~Constructive programming - Martin Löf~~
  * ~~Observable sharing for functional circuit description~~
  * ~~Type-safe Observable Sharing in Haskell -- Andy Gill~~
  * ~~Parametric Higer-Order Abstract Syntax -- Adam Chlipala~~
  * ~~NWO research grant~~

  * Agda Coinductive (some tutorial)
  * ~~[Agda Tutorial](http://people.inf.elte.hu/divip/AgdaTutorial/Index.html)~~
  * ~~[Brutal Meta-introduction to Dependent Types in Agda](http://oxij.org/note/BrutalDepTypes/)~~



## Summaries, etc.


### Names for free

  * Term type similar to the "well-scoped" lambda calculus defined in the Agda exercise
  * Type of free variables represent the context in which they are meaningful

  * The paper models the **untyped** lambda calculus. Differences with typed?

  * Helps with a good compromise between ease of representation ("De Bruijn"-like indices)
    and ease-of-use (named meta-language binders). BUT:
      + How would the representation of sharing work?
      + Similarly, how about recursion?

  * Should we try and attempt a Hardware DSL using these ideas, or keep the nameless approach?


### Abstract Syntax Graphs

A representation for Embedded Domain-Specific Languages.
Intends to deal with observable sharing and recursion in an expressive, yet easy-to-use way.
Also ensures the well-typedness of the EDSL, using the host language's type system.

[Paper (Bruno Oliveira, Andres Lőh)](http://dx.doi.org/10.1145/2426890.2426909)

#### Remarks

  * Typed ASG with Vec instead of Typed Lists


### Structured Graphs

Algebraic datatypes with explicit definition and manipulation of cycles and/or sharing.
The representation of sharing and cycles is inspired by Parametric Higher-Order Abstract Syntax.
Well-formedness of the graph structure is ensured statically.

[Paper (Bruno Oliveira, William Cook)](http://dx.doi.org/10.1145/2364527.2364541)

#### Remarks

  * Values as inductive family / indexed types
      + Not in the first stage (when values are only binary words)


### Parametric Higher-Order Abstract Syntax

[Paper (Adam Chlipala)](http://dx.doi.org/10.1145/1411204.1411226)


### Agda features

  * [Coinductive datatypes](http://wiki.portal.chalmers.se/agda/pmwiki.php?n=ReferenceManual.Codatatypes)
  * [MixFix binders](http://wiki.portal.chalmers.se/agda/pmwiki.php?n=MixFixBinders.MixFixBinders)

#### Remarks

  * How/why exactly we need coinduction / coinductive datatypes?
      + Modelling stateful / sequential circuits
      + Representing the "wires" as streams

  * Do we need streams in the "wires" for the **exclusively-combinational** EDSL?
      * I don't think so
      * Simulation can be performed as just _straightforward_ evaluation
      * Then _extraction_ can be some form of _symbolic evaluation_
