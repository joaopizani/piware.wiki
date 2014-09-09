The "Gates" type class
======================

In the basic circuit datatype (`ℂ`), there is a constructor called `Gate`,
with which "fundamental" logic gates can be used. In Π-Ware, circuit models
are always parameterized by the _library of fundamental gates_ used in it.

A gate library is represented as an instance of the `Gates` typeclass,
in module `PiWare.Gates`. This class has the following methods:

```agda
W : ℕ → Set
W = Vec Atom

record Gates : Set where
    field
        |Gates|     : ℕ
        |in| |out|  : Fin |Gates| → ℕ
        spec        :  (g : Fin |Gates|)
                       → (W (|in| g) → W (|out| g))
```

They are, respectively:

  * The _cardinality_ of the set of gates being considered (`|Gates|`)
  * A mapping from a gate identifier (`Fin |Gates|`) to that gate's input size (`|in|`)
  * A mapping from a gate identifier to that gate's output size (`|out|`)
  * A mapping from a gate identifier to the corresponding _specification function_

A gate's specification function is just an Agda function taking an appropriately-sized
input vector of [[atoms|Atom]] and producing an appropriately-sized output vector.
Notice how `spec` has a dependent type:
the _type_ of the specification function (sizes of the `Words`) depends
on the gate identifier passed as first argument.

As an example, we show the `BoolTrio` instance, a gate library with the typical `{NOT, AND, OR}`
boolean primitives, together with `False` and `True` constants.
Other very useful instances can easily be written, such as gate libraries for binary arithmetic,
cryptographic primitives, etc.

```agda
|BoolTrio| = 5

pattern FalseConst#  = Fz
pattern TrueConst#   = Fs Fz
pattern Not#         = Fs (Fs Fz)
pattern And#         = Fs (Fs (Fs Fz))
pattern Or#          = Fs (Fs (Fs (Fs Fz)))
pattern Absurd# n    = Fs (Fs (Fs (Fs (Fs n))))

|in| |out| : Fin |BoolTrio| → ℕ
|in| FalseConst#  = 0
|in| TrueConst#   = 0
|in| Not#         = 1
|in| And#         = 2
|in| Or#          = 2
|in| (Absurd# ())

|out| _ = 1

spec-false spec-true  : W 0 → W 1
spec-not              : W 1 → W 1
spec-and spec-or      : W 2 → W 1

spec-false  _            = [ false  ]
spec-true   _            = [ true   ]
spec-not    (x ∷ ε)      = [ not x  ]
spec-and    (x ∷ y ∷ ε)  = [ x ∧ y  ]
spec-or     (x ∷ y ∷ ε)  = [ x ∨ y  ]

specs-BoolTrio : (g : Fin |BoolTrio|) → (W (|in| g) → W (|out| g))
specs-BoolTrio FalseConst#  = spec-false
specs-BoolTrio TrueConst#   = spec-true
specs-BoolTrio Not#         = spec-not
specs-BoolTrio And#         = spec-and
specs-BoolTrio Or#          = spec-or
specs-BoolTrio (Absurd# ())

BoolTrio : Gates
BoolTrio = record  { |Gates|  = |BoolTrio|
                   ; |in|     = |in|
                   ; |out|    = |out|
                   ; spec     = specs-BoolTrio }
```

A final important detail to note is that the _specification functions_ for each gate in the library
(in the `BoolTrio` case: `spec-and`, `spec-or`, etc.) need to be accessible (i.e. _not_ private).
This is because they are necessary when proving circuit properties.
