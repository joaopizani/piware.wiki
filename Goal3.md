Goal3: Looping / sequential circuits
------------------------------------

  * Allow for modelling of sequential circuits: Extend the core circuit type with some constructor(s)
    allowing for _loops_ to be formed in a principled way.

      + **OPEN QUESTION:** Should we allow for combinational loops? I don't think so,
        because, in general, synthesis tools forbid (or strongly disencourage) combinational loops.

      + Circuits can be "divided" in purely combinational and potentially sequential.
          - Purely combinational circuits have a behaviour which is _independent of time_,
            and therefore simulating or proving properties about them is simpler.
          - The semantics of purely combinational circuit is akin to a pure function, from finite type α to finite type β.
          - Potentially sequential circuits operate over _time-indexed_ values.
            The output of such a circuit at any moment `t` can depend not only on the values of inputs at `t`, but at any previous point in time.


  * Simulation model for sequential circuits
      + Use _streams_ (coinductive datatype) to represent the inputs and ouputs of sequential circuits.


  * Prove properties about sequential circuits
      + We can define functional correctness of sequential circuits by establishing, for example,
        that the _specification function_ to which they must comply operates over streams.
      + **OPEN QUESTION:** What interesting properties _other than functional correctness_ we could prove?
        Something expressed in temporal logic (LTL) perhaps?

