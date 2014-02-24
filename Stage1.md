Stage1: Exclusively combinational, Lava-like
--------------------------------------------

  * Design a Lava-like EDSL, with constructors for basic logic gates
      + Find a way to model inputs
      + Somehow model circuits with _multiple outputs_
          - Not just tuple/list/vector of "Signals" (circuits, really) as Lava does.

  * Keep track of input/output sizes and have the `Circuit` datatype represent **only "well-sized"** circuits

  * Write evaluation (simulation) function, transforming a circuit into a function from inputs to outputs

  * Write proofs of correctness, by proving equivalence of evaluated circuit with "high-level" function
      + Parameterize these proofs with isomorphisms between "high-level" types and circuit IO types, like in Coquet
