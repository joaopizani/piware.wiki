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
