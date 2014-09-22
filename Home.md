Π-Ware
======

An Embedded Hardware Description Language using Dependent Types.

This wiki describes the Π-Ware project, begun in mid-2014 as the thesis project of my M.Sc programme
at Utrecht University. Π-Ware is an Embedded Domain-Specific Language (EDSL) for hardware design,
packaged as a library for the [Agda](http://wiki.portal.chalmers.se/agda/pmwiki.php) programming language.
It uses the power of dependent types in order to _ban_ certain classes of design mistakes _by construction_,
which means that trying to model a _malformed_ circuit will result in a _type error_.
Also, due to being embedded in Agda, _proofs_ concerning Π-Ware circuit models can be written
in the same language as the the models themselves.

There is a GitHub repository containing **only**
[the Agda source code of the library](https://github.com/joaopizani/piware-agda).
If you are interested in looking at the M.Sc thesis's text and figures,
or some presentations given about Π-Ware, you can go to the
[general Π-Ware repository](https://github.com/joaopizani/piware),
which contains all code **and** documentation related to the project.

Here in the wiki you can find information about how the library is structured,
examples of how to model circuits and some examples of proofs of circuit properties.
Specific instructions on how to install and use the Π-Ware library can be found
in the `README` file of the [library's source code repository](https://github.com/joaopizani/piware-agda).


Pages
-----

### Proposal
[[Application Form|Research-Project-Application]] for the thesis project.

Consists of a very high-level description of the project's goals, in the period between March and August 2014.


### Literature

This page lists technologies and research related to the questions addressed in the project.
There are also some reviews of the literature consulted.

[[Useful Research|Literature]]


### Planning

High-level goals of the project, along with a breakdown of tasks to achieve them,
are found in the [[Goals]] page.

### Library / Usage

Pages detailing the inner workings of the Π-Ware library, and justifying some of the design decisions taken.
Some simple examples of Π-Ware circuit models and proofs.

 * The [[Circuit]] datatypes
 * Abstracting over the type of [[Atom]] used
 * Abstracting over the fundamentals [[gate library|Gates]] used
 * The [[Synthesizable]] type class: mapping Agda types to hardware
 * Simple [[samples of circuit models|CircuitSamples]] and proofs
 * [[Plugs]] – circuits to reorder and reroute wires
