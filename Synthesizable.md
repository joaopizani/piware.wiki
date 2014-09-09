The "Synthesizable" type class
==============================

Words
-----

In PiWare, circuits can be modeled in two levels of abstraction:
the _wire_ (low) level and the _structured_ (high) level.

In the _wire_ level, the type of circuit inputs and outputs is always a **word**, that is,
a sequence containing elements of an atomic type (a type belonging to [[`Atomic`|Atom]]).

```agda
W : ℕ → Set
W = Vec Atom
```

Therefore, the _wire-level circuit type_ (`ℂ`) is parameterized only by the _sizes_ of input and output,
which, intuitively, correspond to the number of "wires" that entering and leaving the circuit.

Synthesizable
-------------

On the _structured_ level, however, the input and output types of circuits are more general.
On this level, circuits can have as input and output any Agda type
belonging to the `⇓W⇑` (read `Synthesizable`) type class.
The `⇓W⇑` class represents a _bijection_, a one-to-one mapping
between elements of a "high-level", structured, datatype and words.

```agda
record ⇓W⇑ (α : Set) {i : ℕ} : Set where
    constructor ⇓W⇑[_,_]
    field
        ⇓ : α → W i
        ⇑ : W i → α
```

Together with the definition of the type class itself,
there are instances defined for products (`_×_`), vectors (`Vec`) and sums (`_⊎_`).
As an example, we show the instance definition for products:

```agda
⇓W⇑-× : ∀ {α i β j} → ⇓W⇑ α {i} → ⇓W⇑ β {j} → ⇓W⇑ (α × β)
⇓W⇑-× {α} {i} {β} {j} sα sβ = ⇓W⇑[ down , up ]
    where down : (α × β) → W (i + j)
          down (a , b) = (⇓ a) ++ (⇓ b)

          up : W (i + j) → (α × β)
          up w with splitAt i w
          up .(⇓a ++ ⇓b) | ⇓a , ⇓b , refl = ⇑ ⇓a , ⇑ ⇓b
```

The combination of these "structural" instances together with instances for "primitive" types
allow a good proportion of _finite_ Agda types to be used with PiWare.
For convenience, the library already provides an instance of `⇓W⇑` for booleans:

```agda
⇓W⇑-𝔹 : ⇓W⇑ 𝔹
⇓W⇑-𝔹 = ⇓W⇑[ singleton , head ]
```
If the user wants to use, let's say, a _record_ type with Π-Ware circuits, then
one way to write the appropriate `Synthesizable` (`⇓W⇑`) instance would be by mapping the elements
of the record into a product and using the provided product instance.

Π-Ware does not yet implement a way to _automatically_ generate instances of `⇓W⇑` for
finite Agda datatypes _in general_, but we believe that such automation is possible
by using Agda's _reflection_ features.
