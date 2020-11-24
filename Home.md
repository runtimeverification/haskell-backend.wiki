For help **getting started** with Haskell, see the [Haskell](https://www.haskell.org/documentation/) website.

To find **documentation and packages**, see the [Stackage](https://www.stackage.org) website.

Please see the [Coding Standards](/kframework/kore/wiki/Coding-Standards).

### Stack

#### Installation

Install [Stack](https://docs.haskellstack.org/en/stable/README/).

#### Options

These Stack options may be useful to Kore developers:

```.yaml
# ~/.stack/config.yaml

ghc-options:
  # Build multiple modules in parallel for local targets.
  # Stack already builds multiple packages in parallel, so we do not want to
  # apply this option to dependencies, or we might run out of memory.
  "$targets": -j8  # Exact choice of thread count may vary.

build:
  # Build vanilla AND profiled libraries.
  # Avoids rebuilding dependencies twice when using --profile.
  library-profiling: true
```

### Cabal

#### Installation

1. Install [`ghcup`](https://www.haskell.org/ghcup/).
2. Install GHC: run `ghcup ghc 8.10.1`.
3. Install Cabal: run `ghcup cabal 3.2`.