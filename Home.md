Wiki of my master's thesis project, entitled
"An Embedded Hardware Description Language using Dependent Types"

### Proposal
[[Application Form|Research-Project-Application-form]]

### Reading
[[Reading Queue|Reading-Queue]]

### Useful research

Technologies and research we are going to possibly use in the design of the EDSL:

[[Useful Research|Useful-Research]]


### Planning

  1. Lava-like _exclusively combinational_ EDSL, circuits with _monomorphic_ IO pins (Stage1)
       + Keeping track and matching IO pin sizes using dependent types
       + Constructors taking "circuits" as inputs and producing circuits
       + Evaluator for this simple EDSL (simulation)

  2. Proving Stage1 circuits's correctness
       + Coquet-like proofs, evaluating a circuit converts it to a function on `Word`s.

  3. Making Stage1 circuits's IO pins more generic
       + Something along the lines of ad-hoc polymorphism to guarantee isomorphisms to binary words

  4. Integrating recursion / making possible to model sequential circuits (Stage2)
       + Use some form of Streams / coinductive types to model circuit IO pins
       + Extra constructors for "fundamental" sequential constructs (flip-flop?)

  5. Proving Stage2 circuits's correctness
       + Using coinduction as proof principle.

