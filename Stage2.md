Stage2: Parameterized Circuits
------------------------------

  * The main Circuit type should be made "flexible" in some way, to allow other "fundamental" gates
      + Not only logical gates, but maybe arithmetic, etc.
      + Implementation suggestion: parameterizing the Circuit **module**

  * We could guarantee that some operations exist on these types
      + To ensure that synthesis makes sense (they should have a size, a VHDL correspondent, etc, etc.)
      + Something along the lines of ad-hoc polymorphism to guarantee this

