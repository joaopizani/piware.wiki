Goal1: Exclusively combinational
================================

What to do
----------

  * Design an EDSL, with constructors for basic logic gates ✓
      + Find a way to model inputs ✓
      + Somehow model circuits with _multiple outputs_ ✓
      + **UPDATE:** Achieving this with a model very similar to Coquet's ✓

  * Keep track of input/output sizes and have the `Circuit` datatype represent **only "well-sized"** circuits ✓

  * Write evaluation (simulation) function, transforming a circuit into a function from inputs to outputs ✓
      + Initially, only for the boolean setting ✓

  * Write proofs of correctness, by proving equivalence of evaluated circuit with "high-level" function ✓
      + Initially, only using boolean "specification" functions ✓
      + Later, parameterize proofs with isomorphisms between "high-level" types and circuit types, like in Coquet ✓
          - **UPDATE:** Done with the `Synthesizable` typeclass ✓


Design notes - How it's done
----------------------------

### Core (low-level) Circuit type

### Synthesizable typeclass

### Circuit (high-level) type

