**(R1)** 1-to-1 correspondence between the KORE language and the KORE API.

**(R2)** KORE faithfully captures the _semantics_ of K.  That is, any variant of K (read _frontend_) is expected to desugar to KORE without any semantic (including modularity) loss.  The only acceptable loss is the concrete syntax convenience.

**(R3)** KORE API should be minimal.  That is, users of it should not have to be aware of any artifacts of particular uses of KORE, such as of potential backends.  For example, specific fields in (enriched) KORE data-structures used by (some, or our) backends to more efficiently have access to information specific to their needs, should not be exposed in the API.

As an analogy, consider the case of an SMT solver.  As a user of (an API of) it, all you need to know is how to interact with it: build formulae, invoke the solver, extract data from the solution (without unnecessarily getting the entire solution, which can be huge), add more constraints, invoke the solver again incrementally, extract more data from the new solution, etc.  You do not care about how the SMT solver enriches its API with internal fields/methods/constructors or data-structures, or if it even implements completely different data-structures that have nothing to do with the API (the so-called _smtlib_).  

Similarly, users of the KORE API should have a minimal interface that they need to be aware of, and be protected from seeing any irrelevant details that have no immediate correspondence with the mathematical definition of K (KORE).
