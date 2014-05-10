Goal1: Exclusively combinational
================================

What to do
----------

  * Design an EDSL, with constructors for basic logic gates ✓
      + Find a way to model inputs ✓
      + Somehow model circuits with _multiple outputs_ ✓
      + **UPDATE:** Achieving this with a model very similar to Coquet's ✓
          - Circuit constructors represent _structural_ combinators

  * Keep track of input/output sizes and have the `Circuit` datatype represent **only "well-sized"** circuits ✓
      + Every circuit is indexed by two natural numbers, representing the _size_ of inputs and outputs.

  * Write evaluation (simulation) function, transforming a circuit into a function from inputs to outputs ✓
      + Initially, only for the boolean setting (and products of booleans) ✓
      + Later for any type belonging to a "Synthesizable" class ✓

  * Write proofs of correctness, by proving equivalence of evaluated circuit with "high-level" function ✓
      + Initially, only using boolean "specification" functions ✓
      + Later, parameterize proofs with isomorphisms between "high-level" types and circuit types, like in Coquet ✓
          - **UPDATE:** Done with the `Synthesizable` typeclass ✓


Design notes - How it's done
----------------------------

### Core (low-level) Circuit type

  * Constructed by _base gates_ or _structural combination_ of smaller circuits
  * Indexed only by _size_ of inputs and outputs
      + **OPEN QUESTION:** Is this viable for simulation? Shouldn't we have more _structure_ in the indices?


### Synthesizable typeclass

  * Represents an _isomorphism_ between a "high-level" type (Agda type) and (binary) words
      + **OPEN QUESTION:** Should it be an _isomorphism_? Or could we make "unidirectional"?
  * Is used to "lift" low-level circuits operating on words to high-level circuits operating on arbitrary types


### Circuit (high-level) type

