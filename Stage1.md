Stage1: Exclusively combinational, Lava-like
--------------------------------------------

  * Design a EDSL, with constructors for basic logic gates
      + Find a way to model inputs
      + Somehow model circuits with _multiple outputs_
          - Not just tuple/list/vector of "Signals" (circuits, really) as Lava does.
      + **UPDATE:** Achieving this with a model very similar to Coquet's

  * Keep track of input/output sizes and have the `Circuit` datatype represent **only "well-sized"** circuits
      + **UPDATE:** Trying to implement a "interface DSL" to define the circuit's port structure

  * Write evaluation (simulation) function, transforming a circuit into a function from inputs to outputs
      + Initially, only for the boolean setting

  * Write proofs of correctness, by proving equivalence of evaluated circuit with "high-level" function
      + Initially, only using boolean "specification" functions
      + Later, parameterize proofs with isomorphisms between "high-level" types and circuit types, like in Coquet
