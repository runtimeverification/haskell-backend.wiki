# Resources

This is a list of resources (readings, talks, etc.) for Kore developers.

## General

Kore developers should have a solid working knowledge of modern Haskell.

- [Haskell Study Plan](https://github.com/soupi/haskell-study-plan).
  "This guide is an opinionated list of resources for learning Haskell. It is aimed at more experienced programmers that would like a denser Haskell tutorial."
- [What I Wish I Knew When Learning Haskell](http://dev.stephendiehl.com/hask).
  "This is a guide for working software engineers who have an interest in Haskell but don’t know Haskell yet. ... If you are a Python or Java software engineer with no Haskell experience, this is the executive summary of Haskell theory and practice for you."

## K Framework

Kore developers should work through the [K Framework tutorial](http://kdocumentation.org/k-distribution/tutorial/) for a high-level view of the project's goals.
Developers need a basic understanding of this material to understand users' needs.

## Language features

- [`TypeApplications`](https://blog.sumtypeofway.com/posts/fluent-polymorphism-type-applications.html)

## Techniques

- [[Reflection]]

### Recursion schemes

- [An Introduction to Recursion Schemes](https://blog.sumtypeofway.com/posts/introduction-to-recursion-schemes.html)
- [Recursion Schemes, Part II: A Mob of Morphisms](https://blog.sumtypeofway.com/posts/recursion-schemes-part-2.html)
- [Recursion Schemes, Part III: Folds in Context](https://blog.sumtypeofway.com/posts/recursion-schemes-part-3.html)
- [Recursion Schemes, Part IV: Time is of the Essence](https://blog.sumtypeofway.com/posts/recursion-schemes-part-4.html)
- [Recursion Schemes, Part 4½: Better Living Through Base Functors](https://blog.sumtypeofway.com/posts/recursion-schemes-part-4-point-5.html)
- [Recursion Schemes, Part V: Hello, Hylomorphisms](https://blog.sumtypeofway.com/posts/recursion-schemes-part-5.html)
- [Recursion Schemes, Part VI: Comonads, Composition, and Generality](https://blog.sumtypeofway.com/posts/recursion-schemes-part-6.html)

### Monad transformers

- [Reader and Writer Monads (Part 4)](https://mmhaskell.com/monads/reader-writer)
- [State Monad (Part 5)](https://mmhaskell.com/monads/state)
- [Monad Transformers (Part 6)](https://mmhaskell.com/monads/transformers)
- [Monad Laws (Part 7)](https://mmhaskell.com/monads/laws)

## Testing

- [Programming with GUTs](https://www.infoq.com/presentations/testing-communication).
  "Kevlin Henney advises on writing Good Unit Tests (GUTs) by treating testing as a form of communication with multiple levels and forms of feedback."
- [Beyond TDD](https://skillsmatter.com/skillscasts/13320-beyond-tdd).
  "People think that if they write a couple of tests that show the happy path and the error path, then they have "100% coverage" and are done. If they add those tests to their continuous delivery pipeline, running with the same inputs on every build, then they get "a full regression suite" and can be confident in that they did not break anything."