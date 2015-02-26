The "Circuit" datatypes
=======================

PiWare is a _deep-embedded_ DSL for hardware description and, as such,
it has a _datatype_ representing circuits.
Furthermore, circuits in PiWare are modelled _structurally_,
which means that circuit constructors are _structural combinators_ (sequential composition, parallel, etc.).

There are two circuit datatypes,
corresponding to the two levels of abstraction described in [Synthesizable](Synthesizable.md).


Sized level
------------

The low level is also called the "sized" level,
as the corresponding datatype is indexed by the _sizes_ of the circuit's input and output ports.

Furthermore, we distinguish between _combinational_ (stateless) and _sequential_ (stateful) circuits.
This distinction is realized by "tagging" the circuit type with `IsComb`,
a datatype with exactly two elements, denoting each of the possibilities.

```agda
data IsComb : Set where σ ω : IsComb
```

Because these tags are used **very** often, we gave them one-character names:
the letter `σ` (sigma) means "combinational", while `ω` (omega) stands for "sequential".

_Side note:_ We chose `ω` to denote "sequential" because sequential circuits have a [simulation](Simulation.md)
semantics defined as a function over _infinite words_ – which in mathematics is denoted as the set `Σω`
(for some alphabet `Σ`).

Very often you will write circuit descriptions that can be simulated **both** in the simple "combinational"
way (single input → single output) **as well as** using stream-based sequential simulation.
These cases, where the description can take any value of `IsComb`, occur so often that there's an
_alias_ for such a circuit type:

```agda
𝐂 : ℕ → ℕ → Set
𝐂 i o = ∀ {p} → ℂ {p} i o
```

The letter `𝐂` here is called `MATHEMATICAL BOLD CAPITAL C` and a circuit with such a type (`𝐂 i o`)
can be used in any context, regardless of whether that context requires a combinational or sequential circuit.

With the combination vs. sequential distinction clear,
let's take a look at the sized-level circuit datatype itself (`ℂ`):

```agda
data ℂ : {p : IsComb} → ℕ → ℕ → Set where
    Nil   : ∀ {n} → 𝐂 n zero
    Gate  : (g# : Gates#) → 𝐂 (|in| g#) (|out| g#)
    Plug  : ∀ {i o} → (Fin o → Fin i) → 𝐂 i o

    DelayLoop : ∀ {i o l} → ℂ {σ} (i + l) (o + l) → ℂ {ω} i o

    _⟫_  : ∀ {i m o p}       → ℂ {p} i m   → ℂ {p} m o   → ℂ {p} i o
    _∥_  : ∀ {i₁ o₁ i₂ o₂ p} → ℂ {p} i₁ o₁ → ℂ {p} i₂ o₂ → ℂ {p} (i₁ + i₂) (o₁ + o₂)
    _|+_ : ∀ {i₁ i₂ o p}     → ℂ {p} i₁ o  → ℂ {p} i₂ o  → ℂ {p} (suc (i₁ ⊔ i₂)) o
```

Apart from the `IsComb` tag (which is an _implicit_ index, guessed by Agda), `ℂ` has two other indices.
These two natural numbers (`ℕ`) represent, intuitively, how many "wires" enter and leave the circuit.

The `Nil` constructor builds an "empty" circuit, which has no outputs and can be made to have any number of inputs.
This `Nil` circuit is _defined to perform no computation_ and can be optimized away during synthesis,
but is useful as a _base case_ in inductively-defined circuit families.

The `Gate` constructor is used to make a circuit (`ℂ`) out of a _fundamental_ gate,
belonging to a _gate library_ defined as instance of the [Gates](Gates.md) class.

An interesting constructor of `ℂ` is `Plug`.
Due to the fact that combinations of circuits are all _nameless_,
sometimes we need to "adjust" the interfaces of two circuits to combine them, and that's what `Plug` does.
To construct a `Plug`-based circuit, you need to provide a function _from outputs to inputs_.
This requirement makes short-circuits (several sources on the same load) impossible,
and also prevents leaving inputs "floating".



Typed level
-----------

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
