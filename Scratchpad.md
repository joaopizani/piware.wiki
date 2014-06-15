TODO / OPEN QUESTIONS
=====================

  * **Synthesizable isomorphism:** Should the `Synthesizable` typeclass be an isomorphism,
    or should we have "unidirectional" conversion (only from high to low-level types)

  * **More or less structure in the "core" circuit indices:** Should we index the "core" (low-level) circuit datatype
    with just the _sizes_ of inputs/outputs (natural numbers) or more _structured_ indices, i.e, products and sequences?

  * **How to represent sequential and looping circuits:**
      + Use coinductive streams ✓
      + **Should we allow combinational loops?** **R: NO** ✓

      + Pure loop constructor
      + Loop + Delay constructor: _forcing_ a delay to happen at each occurrence of a loop
          - "Introducing" a value at the "head" of the stream...

  * **What kind of properties to prove about sequential circuits:**
      + Maybe some temporal logic (LTL)?
      + Do we want to completely define functional correctness in the sequential setting?

