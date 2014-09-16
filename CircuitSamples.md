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

![Block diagram of an XOR circuit](imgs/xor-sample.png)

Considering that plugs are just pieces of "wiring", this sample circuit (`⊻ℂ`) uses five gates:
two copies of NOT (`¬ℂ`), two copies of AND (`∧ℂ`) and one copy of OR (`∨ℂ`).

Having `XOR` defined, we can of course go further into everyone's favourite example(s):
binary adders. Starting with a _half adder_, which takes two bits of input (`a` and `b`)
and produces two bits of output (`carry` and `sum`):

```agda
hadd : ℂ (B × B) (B × B)
hadd =   pFork×
       ⟫ ∧ℂ || ⊻ℂ
```

Going further in the hierarchy, a _full adder_ is built using half adders, and takes three inputs
(`carry-in`, `a` and `b`), producing two bits of output (`carry-out` and `sum`):

```agda
fadd : ℂ ((B × B) × B) (B × B)
fadd =   hadd || pid
       ⟫    pALR
       ⟫ pid  || hadd
       ⟫    pARL
       ⟫ ∨ℂ   || pid
```

Notice how in lines 3 and 5 of the definition of `fadd` we have _associativity plugs_.
The first – `pALR`, meaning "plug Associativity Left to Right" – has type `ℂ ((α × α) × α) (α × (α × α))`,
while the second – `pARL` – does the exact opposite, and has type `ℂ (α × (α × α)) ((α × α) × α)`.

Finally, by using a series of full adders we can have a generically-sized definition for
_ripple-carry adders_. That is, the following definition captures an _inductive family_ of circuits,
parameterized by `n`, the _size_ of the operands.

```agda
ripple : (n : ℕ) → let W = Vec B n in ℂ (B × W × W) (W × B)
ripple zero    = pid || pFst ⟫ pSwap
ripple (suc m) =
      pid   || (pUncons || pUncons ⟫ pIntertwine)
    ⟫     pAssoc
    ⟫ fadd  || pid
    ⟫      pALR
    ⟫ pid   || ripple m
    ⟫      pARL
    ⟫ pCons || pid
    where pAssoc = pARL ⟫ pARL || pid
```

Notice how the type of the adder (`ℂ (B × W × W) (W × B)`) requires both operands to have the same size.
Also, the inductive case (`suc m`), even though it contains several associativity plugs, is still quite
easy to understand: we just use the inductive definition (`ripple m`) along with one extra full adder.

