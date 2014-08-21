The "Circuit" datatypes
=======================

PiWare is a _deep-embedded_ DSL for hardware description and, as such,
it has a _datatype_ representing circuits.
Furthermore, circuits in PiWare are modelled _structurally_,
which means that circuit constructors are _structural combinators_ (sequential composition, parallel, etc.).

There are two circuit datatypes, corresponding to the two levels of abstraction described in [[Synthesizable]].


Wire level
----------

The low level is also called the "wire" level,
and the corresponding datatype is indexed by the _sizes_ of the circuit's input and output ports.

```agda
data ℂ' : ℕ → ℕ → Set where
    Nil : ℂ' zero zero
    Gate : (g# : Gates#) → ℂ' (|in| g#) (|out| g#)
    Plug : ∀ {i o}       → (f : Fin o → Fin i) → ℂ' i o

    DelayLoop : ∀ {i o l} (c : ℂ' (i + l) (o + l)) {p : comb' c} → ℂ' i o

    -- Structure-related
    _⟫'_  : ∀ {i m o}       → ℂ' i m   → ℂ' m o   → ℂ' i o
    _|'_  : ∀ {i₁ o₁ i₂ o₂} → ℂ' i₁ o₁ → ℂ' i₂ o₂ → ℂ' (i₁ + i₂) (o₁ + o₂)
    _|+'_ : ∀ {i₁ i₂ o}     → ℂ' i₁ o  → ℂ' i₂ o  → ℂ' (suc (i₁ ⊔ i₂)) o
```

The two indices in `ℂ' : ℕ → ℕ → Set` represent, intuitively,
how many "wires" enter and leave the circuit, respectively.

The `Gate` constructor is used to make a circuit (`ℂ'`) out of a _fundamental_ gate,
belonging to a _gate library_ defined as instance of the [[Gates]] class.

An interesting constructor of `ℂ'` is `Plug`.
Due to the fact that combinations of circuits are all _nameless_,
sometimes we need to "adjust" the interfaces of two circuits to combine them, and that's what `Plug` does.
To construct a `Plug`-based circuit, you need to provide a function _from outputs to inputs_.
This requirement makes short-circuits (several sources on the same load) impossible,
and also prevents leaving inputs "floating".

### Combinational and sequential circuits ###

Circuits described using the `ℂ'` datatype can be combinational or sequential.
Still, we want to disallow the construction of _combinational loops_.
What we do to achieve this is to have **only one constructor** which can "create" a sequential circuit,
that is, take a combinational circuit and introduce a loop/delay into its structure.
This constructor is the `DelayLoop` constructor:

```agda
DelayLoop : ∀ {i o l} (c : ℂ' (i + l) (o + l)) {p : comb' c} → ℂ' i o
```

Also, we require that the circuit passed as **parameter to be combinational**,
avoiding "nested" loops, which don't make sense
(can always be transformed into non-nested versions).
This requirement is enforced by having an (implicit) parameter of type `comb' c`.
The function `comb'` is a predicate over circuits, defined as follows:

```agda
comb' : ∀ {i o} → ℂ' i o → Set
comb' Nil           = ⊤
comb' (Gate _)      = ⊤
comb' (Plug _)      = ⊤
comb' (DelayLoop _) = ⊥
comb' (c₁ ⟫' c₂)    = comb' c₁ × comb' c₂
comb' (c₁ |' c₂)    = comb' c₁ × comb' c₂
comb' (c₁ |+' c₂)   = comb' c₁ × comb' c₂
```

By defining the predicate this way, and because of the definition of `DelayLoop`, we get the following behaviour:

  * The "fundamental gate constructors" always build pure combinational circuits.
  * `DelayLoop` always builds sequential circuits, and requires a combinational parameter
  * The structural combinators "preserve" the _combinational-ness_ of their parameters
      + For ex. a structural composition is only combinational when **all** its parts are so


Structured level
----------------

The "high-level" circuit datatype (`ℂ`), also known as _structured_ circuit datatype,
basically bundles a low-level description (in terms of gates and sizes)
together with the respective [[Synthesizable]] instances for the input and output types.

```agda
data ℂ (α β : Set) {i j : ℕ} : Set where
    Mkℂ : ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ → ℂ' i j → ℂ α β {i} {j}
```

The only constructor of this type (`Mkℂ`) takes the `⇓𝕎↑` elements as _instance arguments_:
this tells Agda to look for elements of these types _in scope_ using _type-directed search_.
This corresponds approximately to the instance-search mechanism of type classes in Haskell.

Together with the datatype definition, there are several "smart constructors" defined to build these
"high-level" circuits, corresponding approximately to the constructors available on the low level.
For example:

```agda
delayℂ : ∀ {α i β j γ k} → ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ ⦃ sγ : ⇓𝕎⇑ γ {k} ⦄
         → (c : ℂ (α × γ) (β × γ) {i + k} {j + k}) {p : comb c} → ℂ α β {i} {j}
delayℂ ⦃ sα ⦄ ⦃ sβ ⦄ ⦃ sγ ⦄ (Mkℂ c') {p} = Mkℂ ⦃ sα ⦄ ⦃ sβ ⦄ (DelayLoop c' {p})

_⟫_ : ∀ {α i β j γ k} → ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ ⦃ sγ : ⇓𝕎⇑ γ {k} ⦄
      → ℂ α β {i} {j} → ℂ β γ {j} {k} → ℂ α γ {i} {k}
_⟫_ ⦃ sα ⦄ ⦃ sβ ⦄ ⦃ sγ ⦄ (Mkℂ c₁) (Mkℂ c₂) = Mkℂ ⦃ sα ⦄ ⦃ sγ ⦄ (c₁ ⟫' c₂)
```

All of them basically use the underlying constructors from the low level,
together with the proper `Synthesizable` instances,
in order to deliver the interface over structured types.
