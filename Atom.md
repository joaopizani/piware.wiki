Atomic types
============

As said in the page explaining the [[Circuit]] types, low-level circuit models in Π-Ware
can be seen as having a certain number of wires "entering" the circuit and another number of
wires "leaving" it. What exactly can be carried in the wires of a circuit is defined by the `Atomic`
typeclass.

The underlying idea is that an element of an atomic type should be able to be represented in
_digital_ logic, carried over _one_ wire and transmitted in _one_ clock cycle
More complex data should be transmitted and operated upon by using several wires,
or more complex transmission protocols (over multiple clock cycles).

Furthermore, apart from the underlying idea, the types that can be used as `Atom` in Π-Ware are
also restricted by a _practical_ concern: they need to have a one-to-one mapping with a VHDL type.
These restrictions mean that, reallistically, instances of `Atomic` are going to be logic types or,
in general, _small enumerations_.

Here we show the methods of the `Atomic` typeclass:

```agda
record Atomic : Set₁ where
    field
        Atom     : Set
        |Atom|-1 : ℕ
        n→atom   : Fin (suc |Atom|-1) → Atom
        atom→n   : Atom → Fin (suc |Atom|-1)

        inv-left  : ∀ i → atom→n (n→atom i) ≡ i
        inv-right : ∀ a → n→atom (atom→n a) ≡ a

    |Atom| = suc |Atom|-1
    Atom#  = Fin |Atom|
    W = Vec Atom
```

We want our `Atomic` instance to be an _enumeration_.
Therefore we require a "base" `Set`, together with its cardinality (finite).
Then the two methods `n→atom` and `atom→n` establish a bijection between the appropriately-sized
subset of the naturals (`Fin |Atom|`) and the "base" `Set`.
The last two methods (`inv-left` and `inv-right`) are just proofs that the functions are inverses
of each other, and therefore constitute a bijection.

One of the simplest possible instances of `Atomic` is, of course, the one for `Bool`:

```agda
|B|-1 = 1
|B| = suc |B|-1

pattern False#    = Fz
pattern True#     = Fs Fz
pattern Absurd# n = Fs (Fs n)

n→B : Fin |B| → B
B→n : B → Fin |B|

inv-left-B : ∀ i → B→n (n→B i) ≡ i
inv-right-B : ∀ b → n→B (B→n b) ≡ b

inv-left-B   = λ { False#  → refl;  True#  → refl;  (Absurd# ()) }
inv-right-B  = λ { false   → refl;  true   → refl }

Atomic-B = record  { Atom       = B
                   ; |Atom|-1   = |B|-1
                   ; n→atom     = n→B
                   ; atom→n     = B→n
                   ; inv-left   = inv-left-B
                   ; inv-right  = inv-right-B }
```

