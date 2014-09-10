Plugs
=====

One of the constructors of the low-level [[circuit datatype|Circuit]] is `Plug`.
This constructor can be used for "rearranging" wires.
Tasks such as changing the order (commutativity) or grouping (associativity) of wires,
as well as forking (duplicating) or ignoring some outputs can be achieve by using plugs.

The only (explicit) parameter to the `Plug` constructor is a function mapping _output indices_
to _input indices_.
Considering you wish to build a circuit with type `ℂ i o` (having `i` inputs and `o` outputs),
than the parameter you have to pass to `Plug` must have type `Fin o → Fin i`.

By requiring an argument of this type − instead of a function from inputs to outputs,
or just a general relation – two important classes of design mistakes are _ruled out_:

 * **Floating inputs:** a plug, sitting between two other subcircuits (c₁ and c₂) will thus
   connect the _inputs of c₂_ (plug's outputs) to the _outputs of c₁_ (plug's inputs).
   In this way, any connection pattern which would leave an input of c₂ disconnected
   would correspond to a _partial function_, which is not allowed by Agda.
   ![](https://github.com/joaopizani/piware/blob/master/thesis/imgs/plug-seq-disconnected-input.svg)

 * **Short-circuits:** Any connection pattern connecting two or more _sources_
   (plug's inputs) to the same _sink_ (plug's outputs) would correspond to a relation which
   is _not a function_.

Defined in the module `PiWare.Plugs` are several examples of plugs that we believe are
widely applicable when building circuits with _any_ `Atomic` types or gate libraries.

They can be categorized in some classes, such as:

 * Commutativity and associativity (`pSwap`, `pALR`, `pARL`, etc.)
 * Vector-related (`pHead`, `pCons`, `pUncons`, etc.)
 * Forking and selecting (`pForkVec`, `pFork×`, `pFst`, `pSnd`)

To have a better idea of how to define custom plugs, different from the ones already provided,
it is useful to take a look at some simple examples of definitions in `PiWare.Plugs` and `PiWare.Plugs.Core`.

The simplest possible plug is the identity plug – its "connection function" is `id`:

```agda
pid' : ∀ {n} → ℂ' n n
pid' = Plug id

pid : ∀ {α i} → ⦃ ⇓W⇑ α {i} ⦄ → ℂ α α
pid ⦃ sα ⦄ = Mkℂ ⦃ sα ⦄ ⦃ sα ⦄ pid'
```

Notice how plugs are defined in the low (wire) level by using the function mapping outputs to inputs,
and then only "lifted" to the high-level (typed) interface by using the appropriate
`⇓W⇑` (`Synthesizable`) instances. This happens for all plug definitions included in Π-Ware, therefore
in the next examples we only show the low-level definitions.

In the case of commutativity and associativity plugs, we use the related associativity and
commutativity proofs over naturals to rewrite the goal, such that it reduces to the identity.

```agda
pARL' : ∀ {w v y : ℕ} → ℂ' (w + (v + y)) ((w + v) + y)
pARL' {w} {v} {y} = Plug p
where p : Fin ((w + v) + y) → Fin (w + (v + y))
p x rewrite sym (+-assoc w v y) = x

pARL : ∀ {α i β j γ k} → ⦃ sα : ⇓W⇑ α {i} ⦄ ⦃ sβ : ⇓W⇑ β {j} ⦄ ⦃ sγ : ⇓W⇑ γ {k} ⦄
→ ℂ (α × (β × γ)) ((α × β) × γ)
```

