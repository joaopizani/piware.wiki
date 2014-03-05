Stage2: Polymorphic circuits
----------------------------

  * Making Stage1 circuits's IO pins more generic
      + A circuit should be _parameterized_ by a type of the values "carried" in the wires
          - This type should be the same for of circuit subcomponents (all constructors), therefore parameter

  * The main Circuit type should be made "flexible" in some way, to allow other "fundamental" gates

  * We could guarantee that some operations exist on these types
      + To ensure that synthesis makes sense (they should have a size, a VHDL correspondent, etc, etc.)
      + Something along the lines of ad-hoc polymorphism to guarantee this

