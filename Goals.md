Purely combinational circuits (#combinational)
=============================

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

  * Wraps a low-level description together with the appropriate instances of `Synthesizable` for input
    and output types
  * High-level circuit descriptions are typed: a circuit has type `ℂ α β`, where `α` and `β` are Agda `Set`s



Parameterization (#parameterization)
================

Abstract developments using PiWare parameterized in two main ways:

  * Data abstraction: Low-level (core) circuits operate over low-level values,
    but properties are proven and simulation is performed over high-level types.
      + Core circuits operate over _words_
          - _Words_ are sequences of _atoms_
          - _Atom_ is a type parameter throughout the whole development
      + A "typeclass" (Agda equivalent) states that a given Agda type is _"synthesizable"_, i.e,
        isomorphic to _Word_.

  * Behaviour abstraction: There are very few "compulsory" constraints on which "atomic gates" to choose for circuits.
    The core circuit type can therefore be parameterized by a record describing the **interface and behaviour** of a set of atomic gates.
      + Atomic here means indivisible _from the point of view of simulation_ (simulation doesn't look inside an atom)
      + Actually, PiWare targets _synthesis_ (to FPGAs or ASICs), and _ultimately even "atoms" are divisible_, as in nuclear physics :)
          - The "subatomic particles" are _technology primitives_, and can be, for example, AND, OR, NOT.
      * For each atomic gate, there is:
          - Its structure (in terms of subatomic primitives)
          + Its behaviour (as a function from word to word)
      * When simulating a circuit, in the case of an atomic gate, we just compute using its respective behaviour function



Looping / sequential circuits (#sequential)
=============================

  * Allow for modelling of sequential circuits: Extend the core circuit type with some constructor(s)
    allowing for _loops_ to be formed in a principled way.

      + **OPEN QUESTION:** Should we allow for combinational loops? I don't think so,
        because, in general, synthesis tools forbid (or strongly disencourage) combinational loops.

      + Circuits can be "divided" in purely combinational and potentially sequential.
          - Purely combinational circuits have a behaviour which is _independent of time_,
            and therefore simulating or proving properties about them is simpler.
          - The semantics of purely combinational circuit is akin to a pure function, from finite type α to finite type β.
          - Potentially sequential circuits operate over _time-indexed_ values.
            The output of such a circuit at any moment `t` can depend not only on the values of inputs at `t`, but at any previous point in time.

  * Simulation model for sequential circuits
      + Use _streams_ (coinductive datatype) to represent the inputs and ouputs of sequential circuits.

  * Prove properties about sequential circuits
      + We can define functional correctness of sequential circuits by establishing, for example,
        that the _specification function_ to which they must comply operates over streams.
      + **OPEN QUESTION:** What interesting properties _other than functional correctness_ we could prove?
        Something expressed in temporal logic (LTL) perhaps?



Synthesis (#synthesis)
=========

It should be possible for circuits described using PiWare to be _compiled_ to VHDL form.
More specifically, the circuits should be synthesizable, i.e, they should be compiled to the _synthesizable subset_ of VHDL.

The details on how exactly to do this are not yet clear, but we envision at least the following subgoals:

  * Model VHDL's abstract syntax

  * Convert circuits from PiWare to VHDL abstract syntax

  * Convert VHDL abstract to concrete syntax

