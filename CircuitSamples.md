Circuit Samples
===============

To give an idea on how to write circuit models in Π-Ware,
we show and give commentary on some really simple examples of boolean circuits.

The `Atom` type used in the following examples is `Bool`, and the `Gates` library used
is `BoolTrio` (`{NOT, AND, OR}`), as described in the [[Gates]] page of this wiki.

Our first example is an `XOR` gate (denoted by `⊻ℂ`):

```agda
⊥ℂ ⊤ℂ : ℂ ⊤ B
⊥ℂ = Mkℂ (Gate FalseConst#)
⊤ℂ = Mkℂ (Gate TrueConst#)

¬ℂ : ℂ B B
¬ℂ = Mkℂ (Gate Not#)

∧ℂ ∨ℂ : ℂ (B × B) B
∧ℂ = Mkℂ (Gate And#)
∨ℂ = Mkℂ (Gate Or#)

⊻ℂ : ℂ (B × B) B
⊻ℂ =   pFork×
     ⟫ (¬ℂ || pid ⟫ ∧ℂ) || (pid || ¬ℂ ⟫ ∧ℂ)
     ⟫ ∨ℂ
```

We use in this example all of the fundamental gates available in the
gate library, as well as both _sequential_ and _parallel_ composition.
Furthermore, two kinds of [[plugs|Plugs]] are used: `pid` and `pFork×`.

The `pid` plug is the identity plug, i.e., it "passes" its input unchanged to the output.
The `pFork×` plug has type `α → α × α` and, thus, duplicates its input.
The architecture of the circuit becomes clear with a block diagram.
Also notice how there is a one-to-one correspondence between the block diagram and the Π-Ware model:

<div id="imgdiv-xor"><style type="text/css" scoped> #imgdiv-xor img { width:400px };</style>

  ![Block diagram of an `XOR` circuit](https://raw.githubusercontent.com/joaopizani/piware/master/thesis/imgs/xor-sample.svg)

</div>

Considering that plugs are just pieces of "wiring", this sample circuit (`⊻ℂ`) uses five gates:
two copies of NOT (`¬ℂ`), two copies of AND (`∧ℂ`) and one copy of OR (`∨ℂ`).
