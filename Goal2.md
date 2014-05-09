Goal2: Parameterization
------------------------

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

