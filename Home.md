Wiki of my master's thesis project, entitled
"An Embedded Hardware Description Language using Dependent Types"

### Proposal
[[Application Form|Research-Project-Application-form]]

### Literature

Technologies and research related to the questions addressed in the project:

[[Useful Research|Useful-Research]]


### Documentation / Planning

  1. **[[Stage1]]**: _Exclusively combinational_ EDSL, monomorphic IO pins
       * Proving correctness of Stage1 circuits

  2. **[[Stage2]]**: Circuit type _polymorphic_ over the type of values _carried in_ the wires
       + Adapt definition of _fundamental_ gates to make sense with new flexible Circuit definition
       * Possibly adapt proofs / lemmas / etc.

  3. **[[Stage3]]**: Integrate recursion / make possible sequential circuits
       * Model IO with Streams / coinduction

