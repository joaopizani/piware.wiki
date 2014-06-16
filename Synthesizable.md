The "Synthesizable" type class
==============================

Words
-----

In PiWare, inputs and outputs of circuits can be modeled in two levels of abstraction:
the _wire_ (low) level and the _structured_ (high) level.

In the _wire_ level, the type of circuits inputs and outputs is always a **word**, that is,
a sequence containing elements of an atomic type (a type belonging to `Atomic`).

```agda
𝕎 : ℕ → Set
𝕎 = Vec Atom
```

Synthesizable
-------------

Therefore, the _wire-level circuit type_ is parameterized only by the sizes of its input and output,
which, intuitively, correspond to the number of "wires" that enter and leave the circuit.

On the _structured_ level, however, the input and output types of circuits are much more generic.
On this level, circuits can have as input and output any type belonging to the `Synthesizable` type class.
The `Synthesizable` type class represents an _isomorphism_, a one-to-one mapping
between elements of a "high-level", structured, datatype and words.

```agda
record ⇓𝕎⇑ (α : Set) {i : ℕ} : Set where
    constructor ⇓𝕎⇑[_,_]
    field
        ⇓ : α → 𝕎 i
        ⇑ : 𝕎 i → α
```

Together with the definition of the type class itself,
there are instances defined for products, vectors and co-products (sums).
As an example, we show the instance definition for products:

```agda
⇓𝕎⇑-× : ∀ {α i β j} → ⇓𝕎⇑ α {i} → ⇓𝕎⇑ β {j} → ⇓𝕎⇑ (α × β)
⇓𝕎⇑-× {α} {i} {β} {j} sα sβ = ⇓𝕎⇑[ down , up ]
    where down : (α × β) → 𝕎 (i + j)
          down (a , b) = (⇓ a) ++ (⇓ b)

          up : 𝕎 (i + j) → (α × β)
          up w with splitAt i w
          up .(⇓a ++ ⇓b) | ⇓a , ⇓b , refl = ⇑ ⇓a , ⇑ ⇓b
```

The combination of these basic "structural" instances together with some instances for "primitive" types
should allow a good proportion of _finite_ Agda types to be used with PiWare.
For convenience, the library already provides an instance of `Synthesizable` for booleans:

```agda
⇓𝕎⇑-𝔹 : ⇓𝕎⇑ 𝔹
⇓𝕎⇑-𝔹 = ⇓𝕎⇑[ singleton , head ]
```

Instance search
---------------

Currently, the usage of `Synthesizable` instances to write circuit models is not as easy as we wished,
due to the in which Agda's _instance search_ mechanism works.
The algorithm will look for any matching (with matching type) instance defined in scope,
but it does not perform _recursive search_.

That implies, for example, that even if **both** the `⇓𝕎⇑-×` and `⇓𝕎⇑-𝔹` definitions are in scope,
Agda will **not** construct atomatically the instance for `𝔹 × 𝔹`.
We need to "help" instance search by providing a local definition ourselves, as follows:

```agda
¬∧ℂ : ℂ (𝔹 × 𝔹) 𝔹
¬∧ℂ = ∧ℂ ⟫ ¬ℂ
    where ⇓𝕎⇑-𝔹×𝔹 : ⇓𝕎⇑ (𝔹 × 𝔹)
          ⇓𝕎⇑-𝔹×𝔹 = ⇓𝕎⇑-× ⇓𝕎⇑-𝔹 ⇓𝕎⇑-𝔹
```

We still expect to be able to ameliorate this situation by using some current reflection/proof search library,
or (as promised in the Agda bug tracker) with a future version of Agda supporting _recursive instance search_.
