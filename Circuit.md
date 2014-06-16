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
data ℂ' (AI : AtomInfo) : ℕ → ℕ → Set where
    -- Fundamental gates
    Not : ℂ' AI 1 1
    And : ℂ' AI 2 1
    Or  : ℂ' AI 2 1

    -- Introduce loop, make sequential
    DelayLoop : {i o l : ℕ} (c : ℂ' AI (i + l) (o + l)) {p : comb' c} → ℂ' AI i o

    -- Structure-related
    Plug : {i o : ℕ} → (f : Fin o → Fin i) → ℂ' AI i o
    _⟫'_ : {i m o : ℕ} → ℂ' AI i m → ℂ' AI m o → ℂ' AI i o
    _|'_ : {i₁ o₁ i₂ o₂ : ℕ} → ℂ' AI i₁ o₁ → ℂ' AI i₂ o₂ → ℂ' AI (i₁ + i₂) (o₁ + o₂)
    _|+'_ : {i₁ i₂ o : ℕ} → ℂ' AI i₁ o → ℂ' AI i₂ o → ℂ' AI (suc (i₁ ⊔ i₂)) o
```

The two natural numbers in `{i o : ℕ} → ℂ' i o` represent, intuitively,
how many "wires" enter and leave the circuit, respectively.

An interesting constructor of `ℂ'` is `Plug`.
Due to the fact that combinations of circuits are all _nameless_,
sometimes we need to "adjust" the interfaces of two circuits to combine them, and that's what `Plug` does.
For example, it can be used to "duplicate" outputs (as in `𝔹 → 𝔹 × 𝔹`)
or for associativity changes (such as `𝔹 × (𝔹 × 𝔹) → (𝔹 × 𝔹) × 𝔹`).
More generally, plugs are used for any sort of "rearrangement" of wires, without performing any computation.

### Combinational and sequential circuits ###

Circuits described using the `ℂ'` datatype can be combinational or sequential.
Still, we want to disallow the construction of _combinational loops_.
What we do to achieve this is to have **only one constructor** which can "create" a sequential circuit,
that is, take a combinational circuit and introduce a loop/delay into its structure.
This constructor is the `DelayLoop` constructor:

```agda
DelayLoop : {i o l : ℕ} (c : ℂ' AI (i + l) (o + l)) {p : comb' c} → ℂ' AI i o
```

Also, we require that the circuit passed as **parameter to be combinational**,
and that is implemented by having an (implicit) parameter of type `comb' c`.
The function `comb'` is a predicate over circuits, defined as follows:

```agda
comb' : ∀ {AI i o} → ℂ' AI i o → Set
comb' Not           = ⊤
comb' And           = ⊤
comb' Or            = ⊤
comb' (Plug f)      = ⊤
comb' (DelayLoop c) = ⊥
comb' (c₁ ⟫' c₂)    = comb' c₁ × comb' c₂
comb' (c₁ |' c₂)    = comb' c₁ × comb' c₂
comb' (c₁ |+' c₂)   = comb' c₁ × comb' c₂
```

By defining the predicate this way, and because of the definition of `DelayLoop`, we get the following behaviour:

  * The "fundamental gate constructors" (`Not`, `And`, `Or`) and `Plug` always build combinational circuits
  * `DelayLoop` always builds sequential circuits, and requires a combinational parameter
  * The structural combinators "preserve" the _combinational-ness_ of their parameters
      + A structural composition is only combinational when **all** its parts are so


Structured level
----------------

The "high-level" circuit datatype, also known as _structured_ circuit datatype,
basically bundles a low-level description (in terms of gates and sizes)
together with the respective [[Synthesizable]] instances for the input and output types.

```agda
data ℂ (α β : Set) {i j : ℕ} : Set where
    Mkℂ : ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ → ℂ' AI i j → ℂ α β {i} {j}
```

The only constructor of this type (`Mkℂ`) takes the `⇓𝕎↑` elements as _instance arguments_,
what tells Agda to look for elements of these types _in scope_ using _type-directed search_.
This corresponds approximately to the instance-search mechanism of type classes in Haskell, for example.

Together with the datatype definition, there are several "smart constructors" defined to build these
"high-level" circuits, which correspond approximately to the constructors available on the wire level.
For example:

```agda
delayℂ : ∀ {α i β j γ k} → ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ ⦃ sγ : ⇓𝕎⇑ γ {k} ⦄
         → (c : ℂ (α × γ) (β × γ) {i + k} {j + k}) {p : comb c} → ℂ α β {i} {j}
delayℂ ⦃ sα ⦄ ⦃ sβ ⦄ ⦃ sγ ⦄ (Mkℂ c') {p} = Mkℂ ⦃ sα ⦄ ⦃ sβ ⦄ (DelayLoop c' {p})

_⟫_ : ∀ {α i β j γ k} → ⦃ sα : ⇓𝕎⇑ α {i} ⦄ ⦃ sβ : ⇓𝕎⇑ β {j} ⦄ ⦃ sγ : ⇓𝕎⇑ γ {k} ⦄
      → ℂ α β {i} {j} → ℂ β γ {j} {k} → ℂ α γ {i} {k}
_⟫_ ⦃ sα ⦄ ⦃ sβ ⦄ ⦃ sγ ⦄ (Mkℂ c₁) (Mkℂ c₂) = Mkℂ ⦃ sα ⦄ ⦃ sγ ⦄ (c₁ ⟫' c₂)
```

All of them basically use the underlying constructors at wire level,
together with the proper `Synthesizable` instances, in order to deliver the interface over structured types.

