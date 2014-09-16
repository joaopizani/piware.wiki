Circuit Samples
===============

Combinational circuits
----------------------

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


Sequential circuits
-------------------

The examples we have seen until now are said to be "combinational" (or "combinatorial"), which means
their output at any given point in time is simply some function of their inputs at that time,
as they do not keep any _state_.

However, _state-holding_ (A.K.A _sequential_) circuits are very important in digital design: circuits implementing
communication protocols, memory elements, etc. are all sequential.
In Π-Ware, these circuits can be modelled by using the `DelayLoop` constructor from the
[[low-level circuit datatype|Circuit]] (`ℂ'`).
This constructor takes a combinational circuit as parameter, and "loops" one of its outputs back into
one of its inputs. The corresponding semantics is that this "looped back" value is available for the
combinational part when calculating the _next_ output value, thus the "delay" part in `DelayLoop`.

It's much more convenient, though, to use a simple example of sequential circuit to see `DelayLoop` in action.
The circuit shown below is a 1-bit binary register (`reg`).
It takes two inputs (`input` and `load`) and produces one output.
At any moment (clock cycle) when the `load` pin is high, the register's output will be equal to `input`,
and the register's _internal state_ will be "set" to the value present at `input` on that moment.
On the other hand, whenever `load` is low, the value present at `input` will be ignored
and the register's output will reflect its internal state.

```agda
reg : ℂ (B × B) B
reg = delayℂ comb
    where rearrange = pSwap || pid  ⟫  pALR  ⟫  pid || pSwap
          comb      = rearrange  ⟫  mux2to1  ⟫  pFork×
```

Notice how, in this example, we very explicitly name the combinational part of the circuit (`comb`),
and then use the `delayℂ` _smart constructor_ to wrap this combinational part.
There are several plugs used in the definition (`pSwap`, `pFork×`, `rearrange`, etc.),
but the "heart" of the circuit – that is, the part that actually performs computation – is
the `mux2to1`, used to "decide" whether to output the internal state or the current value at `input`.

The block diagram of `reg` shows clearly the "loop" built by using `delayℂ`,
along with the delay element (a clocked _latch_) inserted midway through the loop's path.
In this diagram the `input` and `load` inputs to the circuit are labeled respectively by `i` and `ℓ`.

![Block diagram of a 1-bit register](imgs/register.png)

