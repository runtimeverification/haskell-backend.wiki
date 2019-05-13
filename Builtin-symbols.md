[Pull Request #632](https://github.com/kframework/kore/pull/632/files) is a self-contained example of adding a builtin symbol. When adding a builtin symbol, we should add:

1. An entry to the hooks document.
1. A symbol verifier.
1. An evaluator for concrete arguments (at least).
1. A declaration to `Test.Kore.Builtin.Definition`.
1. A few tests with different concrete arguments. 