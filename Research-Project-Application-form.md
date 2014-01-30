### Student

  * **Name of M.Sc programme:** Computing Science
  * **First and last name of student:** João Paulo Pizani Flor
  * **Email address:** [joaopizani@gmail.com](mailto:joaopizani@gmail.com)
  * **Student number:** 3860418

### Project supervisor (first examiner)

  * **Name and title:** Dr. W. S. Swierstra
  * **Faculty, department and research group:**
    Faculteit Bètawetenschappen - Departement Informatica - Software Technology
  * **Email address:** [w.s.swierstra@uu.nl](mailto:w.s.swierstra@uu.nl)

### Second examiner

  * **Name and title:** Prof. Dr. Johan Jeuring
  * **Faculty and research group:**
    Faculteit Bètawetenschappen - Departement Informatica - Software Technology
  * **Email address:** [j.t.jeuring@uu.nl](mailto:j.t.jeuring@uu.nl)

### Research Project

  * **Title:** An Embedded Hardware Description Language using Dependent Types
  * **Location:** Faculteit Bètawetenschappen - Center for Software Technology
  * **Starting date:** 10-02-2014
  * **Ending date:** 03-09-2014
  * **Number of ECTS:** 40

#### Short description of the project

Computer hardware has experienced a steady increase in complexity in the last decades.
As the chip manufacturing process comes closer to its physical limits,
processing power **cannot** be extracted anymore just by increasing transistor density.

Now hardware designers face new challenges, and have to consider low-level concerns
(such as error-correction, layout, etc.) earlier in the design process.
These early optimization concerns make hardware validation and verification hard and costly.

We believe that recent developments in programming language research,
more specifically the advent of dependently-typed programming,
can be used to make hardware design a more efficient and less error-prone activity,
thus making the designed systems more reliable.

This project aims to develop an Embedded Domain-Specific Language (EDSL) for hardware description,
hosted in a dependently-typed programming language.
The developed EDSL would provide the dollowing benefits:

  * The expressive type system of the host language will prevent big classes of design errors
    earlier, lowering the costs of simulation.

  * Properties defining circuit behaviour can be expressed in the _type_ of the circuit,
    and a circuit model belonging to the type _provably_ satisfies the property.

  * It will be possible to simulate and _extract_ models written in our EDSL to other
    (lower-level) hardware description languages, preserving correctness.

The project encompasses two main stages:
in the first stage, the focus lies on the capability to model _combinational_ circuits,
simulate these circuits and extract netlists from them.
After this stage, we will incorporate into the EDSL the capability to model _sequential_ circuits,
with the same simulation and extraction characteristics.

As final products of the research project, we intend to deliver a library for hardware description
written in the Agda programming language, as well as naturally the thesis report,
describing the theoretical underpinnings of the project and covering usage of the library.


### Agreements between student and supervisors

  * **Number of hours available for supervision:** Approx. 30h
  * **Planning/timing of the supervision:** Weekly meetings
  * **Agreed student work load:** Full time / Exclusive dedication
  * **Student absence:** None planned
  * **Supervisor absence:** 3 weeks of holidays, possible conferences.
  * **Intermediate evaluations of student performance:**
    Project evaluation meetings on April 17th and June 26th, 2014.
  * **Presentations to be held:** Final presentation in late August, possible conference talks.
  * **Lab/group meetings to be attended:** Software Technology reading club, whenever appropriate.

