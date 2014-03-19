Stage1: Exclusively combinational
=================================

Goals
-----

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


Design notes
------------

### Wires (interface type)

One of the goals of using dependent types in our circuit descriptions is
to _ban_ entire classes of design mistakes that could occur in an HDL with a less expressive type system.
For example, we don't want the connection of circuits with mismatching port sizes to leave "fluctuating" wires,
nor we want to allow short circuits. These "malformed" circuits should be **type-incorrect**.

One important point is how to represent a circuit's **interface** (it's input and output ports) at the type level.
Constructors and combinator functions shouldn't allow for the combination of circuits with _mismatching interfaces_.
Initially, we considered only _size_ information to represent the interface of a circuit.
Our 1st "attempt" at a circuit datatype was as follows:

```agda
data ℂ₁ (α : Set) : ℕ → ℕ → Set where
    Not  : ℂ₁ α 1 1
    And  : ℂ₁ α 2 1
    _>>_ : {i m o : ℕ} → ℂ₁ α i m → ℂ₁ α m o → ℂ₁ α i o
    ...
```

In this description, the circuit datatype is **indexed** simply by two natural numbers indicating,
respectively, the **total size** of all inputs and total size of all outputs of that circuit.
This representation is easy to work with (simulation, etc.),
and already prevents the "floating wire" class of design mistakes.
However, we want to **synthesize** the circuits modeled with PiWare into VHDL,
and using just naturals as indices for our main circuit datatype provides **too little information** for synthesis.

Consider, for example, a circuit with the following type:

```agda
ℂ Bool 6 4
```

This could be the type of a 3-bit wide ripple-carry adder (having 2 inputs).
It could _also_ be, just as well, the type of an instruction decoder for a RISC CPU, with 6 single-bit inputs.
From the type with natural indices, we can not deduce how the ports of the circuit are _structured_.

Therefore we use, as indices for the `ℂ` datatype, values of the following datatype:

```agda
data Wires : Set where
    ↿    : Wires
    _⊠_ : Wires → ℕ     → Wires  -- a vector of 'n+1' wires
    _⊞_ : Wires → Wires → Wires
```

The type `Wires` is the type of a circuit's input (or output) _interface_.
It describes the whole set of input (or output) ports for a circuit
(description which is done in VHDL by the `Port` component of an `entity` declaration).
A circuit interface can be a single wire (denoted by `↿`, resembling the digit 1).
It can also be a vector of wires, or a sum of two interfaces.
Using this new datatype, the type of circuit which before was `ℂ Bool 6 4` can now be:

  * `ℂ Bool ((↿ ⊠ 2) ⊞ (↿ ⊠ 2)) ((↿ ⊠ 2) ⊞ ↿)` for the ripple-carry adder
  * `ℂ Bool (↿ ⊞ ↿ ⊞ ↿ ⊞ ↿ ⊞ ↿ ⊞ ↿) (↿ ⊞ ↿ ⊞ ↿ ⊞ ↿)` for the CPU decoder


### Circuit datatype

Our circuit datatype is indexed by two values of type `Wires`, carrying the structure of the circuit's I/O interface,
and has the following constructors:

```agda
data ℂ (α : Set) : Wires → Wires → Set where
    Not : ℂ α ↿ ↿
    And : ℂ α (↿ ⊞ ↿) ↿
    Or  : ℂ α (↿ ⊞ ↿) ↿
    Plug : ∀ {i o} → (f : ⟬ o ⟭ → ⟬ i ⟭) → ℂ α i o
    _⟫_  : ∀ {i m o} → ℂ α i m → ℂ α m o → ℂ α i o
    _||_ : ∀ {i₁ o₁ i₂ o₂} → ℂ α i₁ o₁ → ℂ α i₂ o₂ → ℂ α (i₁ ⊞ i₂) (o₁ ⊞ o₂)
```

Roughly, the constructors of `ℂ` can be split in two groups:

  * Computational _primitives_
  * Structural _combinators_

In the above excerpt, the computational primitives would be `Not`, `And` as well as `Or`.
These circuits are "atomic", they are not formed by any sub-circuits.
The set of computational primitives for the circuit datatype might changes as the project evolves,
but they should satisfy the laws of boolean algebra.
Note, though, that the `ℂ` definition is parameterized by a type `α`,
so the computational primitives need not necessarily range over boolean values.
They could also, for example, range over some form of multi-valued logic.
