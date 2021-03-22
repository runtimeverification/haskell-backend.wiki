1. First make sure that you clone and build the KEVM semantics repo (https://github.com/kframework/evm-semantics) according to the instructions on the repo page.
2. Go into the repo and open the primary Makefile in a text editor. Change the variables `TEST_CONCRETE_BACKEND` and `TEST_SYMBOLIC_BACKEND` to have the value `haskell` like so:
```
# Tests
# -----

TEST_CONCRETE_BACKEND := haskell
TEST_SYMBOLIC_BACKEND := haskell
```
3. Do not edit the `./kevm` file, unless you're willing to rebuild after, as it won't have any effect. The actual script being run is `.build/usr/bin/kevm` which I believe is a copy of `./kevm` created during the building process. On the same note, if you need to run individual kevm commands, use `.build/usr/bin/kevm` rather than `./kevm`.
4. Just to be sure, remove the executables `kore-exec  kore-format  kore-parser  kore-prof  kore-repl` from your standard frontend distribution and from the KEVM repo so that the ones from your experimental backend will be run instead.
5. Go to your modified clone of the backend repo and follow the steps in "Haskell Profiling" (https://github.com/kframework/kore/wiki/Profiling).
6. While in your modified shell, run `env GHCRTS='-p -l-au' make -C path/to/evm-semantics target` where `path/to/evm-semantics` is the path to your `evm-semantics` clone and target is a make target that you want to test your experimental backend against.
7. You may want to set that target to only one single test at a time (followed by a manual save of the eventlog/prof produced) rather than an entire test-suite as that might give back eventlogs/profiles that are mashed together.
8. At this stage I would also recommend adding some flags to the kevm invocations in the Makefile like `--dry-run` just to make sure that the correct backend is being used. For extra assurance, use the `--dry-run` flag in tandem with `--haskell-backend-command path/to/experimental/kore-exec` and make sure that the backend command printed out starts with your `path/to/experimental/kore-exec`. If that's the case, feel free to remove the `--dry-run` flag and to continue with the test executions.