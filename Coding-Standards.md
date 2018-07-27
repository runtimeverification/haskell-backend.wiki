## Build options

The project is built with [Stack][stack].
The build must succeed with the `--pedantic` option.

## Test coverage

New features must include appropriate test coverage.
Significant changes to existing features must maintain (and should improve) test coverage.

## Documentation

### Semantics

All Kore features must be documented in [The Semantics of K][semantics].

### API

All exported top-level declarations of a module must be documented with Haddock.
All top-level declarations should be documented with Haddock.
Documentation length should be proportional to the logarithm of declaration length.

#### Functions

Begin each function declaration with a brief sentence describing its purpose in imperative form.
(The preceeding sentence is in imperative form.)
Describe each argument in the type signature with a short noun phrase;
given a more detailed description in the documentation at the top-level if necessary.
In particular, describe any conditions that must be satisfied by the arguments.
Describe the return value in the top-level documentation, not in the type signature (where it will be mangled by hindent).

#### Types

Describe not only the structure but the *purpose* of each type.
Describe each record field and constructor of a data type.

#### Classes and instances

Each class declaration should describe the laws obeyed by its instances.

It is not usually necessary to document instance declarations,
unless multiple lawful instances could exist for a type.
For example, `Monoid` generally admits sum and product instances.

## Code style

Use [hindent][hindent] to indent and format code with the settings provided by this project.
Most editors can be configured to run hindent automatically.

### Names

Names must use CamelCase;
beginning with a lower-case letter for functions,
and beginning with an upper-case letter for types.

Abbreviations written in CamelCase should not be fully-capitalized.
For example, write `HttpServer` instead of `HTTPServer`.
However, abbreviations can be capitalized if a name consists only of an abbreviation, e.g. `IO` or `AST`.
Abbreviations that are not in common use should be avoided.

Exported names should not use a prefix to replace namespaces or import qualification.

Name length should be inversely proportional to scope.
Short names (one or two letters) should be avoided unless the meaning is clear from context and the context is small.

#### Modules

Module names should be singular nouns.

Test suite modules should be under the `Test` top-level hierarchy.
Test suite module names should correspond to the name of the module(s) they test.

#### Data types

Data types with one constructor must use the type name for the constructor name,
```.hs
data User = User Int String
```

Data constructors with multiple fields should be a record.

The field name of a `newtype` must be the type name prefixed by `un` or `get`,
```.hs
newtype Coin = Coin { getCoin :: Int }
```

Record field names should be short and unambiguous in the context of the type.
Record field names should not be prefixed by the type name.
Record field names may be shared between types using [`DuplicateRecordFields`][DuplicateRecordFields].
For example,
```.hs
data NetworkConfig =
    NetworkConfig
    { delay :: Microsecond
    , port :: Word
    }
```

Record fields must not be used as selector functions if they may be partial; use pattern matching instead, e.g.
```.hs
case config of
    NetworkConfig { delay = theDelay } -> theDelay
```

Unqualified record fields must not be used as selector functions; use [`NamedFieldPuns`][NamedFieldPuns] instead, e.g.
```.hs
case config of
    NetworkConfig { delay } -> delay
```

### Imports

Imports should be grouped in the following order:

1. External testing library modules (test suite only)
1. Other external library modules
1. Local library modules
1. Local target modules (for the specific executable or test)

Put one blank line between each group of imports.
Each group will be sorted alphabetically by hindent.

Modules (except `Prelude`) from external libraries must be imported qualified or with an explicit import list.
Qualified imports and explicit import lists should also be used for local imports.

### Pragmas

Put declaration pragmas immediately following the declaration. For example,
```.hs
id :: a -> a
id x = x
{-# INLINE id #-}
```

### Laziness

Constructor fields should typically be strict,
```.hs
-- Good
data Point =
    Point
    { pointX :: !Double  -- ^ X coordinate
    , pointY :: !Double  -- ^ Y coordinate
    }

-- Bad
data Point =
    Point
    { pointX :: Double  -- ^ X coordinate
    , pointY :: Double  -- ^ Y coordinate
    }
```

Simple fields may be unpacked,
```.hs
data Point =
    Point
    { pointX :: {-# UNPACK #-} !Double  -- ^ X coordinate
    , pointY :: {-# UNPACK #-} !Double  -- ^ Y coordinate
    }
```

Function arguments should typically be lazy.
One case that calls for strict arguments is recursion with an accumulator,
```.hs
mysum :: [Int] -> Int
mysum = go 0
  where
    go !acc []    = acc
    go acc (x:xs) = go (acc + x) xs
```

### Point-free style

Point-free style should be used sparingly.
For a counterexample,
```.hs
-- This is hard to read:
f = (g .) . h
```

## Language extensions

The following language extensions are enabled project-wide by default:

- BangPatterns
- ConstraintKinds
- DataKinds
- DeriveDataTypeable
- DeriveFoldable
- DeriveFunctor
- DeriveGeneric
- DeriveTraversable
- DuplicateRecordFields
- ExistentialQuantification
- FlexibleContexts
- FlexibleInstances
- FunctionalDependencies
- GADTs
- GeneralizedNewtypeDeriving
- InstanceSigs
- LambdaCase
- MonoLocalBinds
- MultiParamTypeClasses
- NamedFieldPuns
- OverloadedStrings
- PatternSynonyms
- PolyKinds
- RankNTypes
- RecordWildCards
- ScopedTypeVariables
- StandaloneDeriving
- TypeApplications
- TypeFamilies
- TypeSynonymInstances
- UndecidableInstances
- ViewPatterns

The following language extensions may be enabled on a per-module basis:

- TemplateHaskell

The following language extensions are permitted, but discouraged:

- AllowAmbiguousTypes

## Pull requests

The history of a pull request should tell a reasonable story, rather than recording an exact history.

The project should be buildable at each commit to allow `git bisect` to work easily.
All tests must pass at the tip of the pull request.

If a pull request introduces a bug that is later fixed in the same pull request,
the bug should be removed from history by squashing (using `git rebase`) its resolution into its introduction.
The `--fixup` option to `git commit` is useful for automatically squashing bugs.
A bug may be preserved in the pull request history if it is especially tricky or demonstrates a problem in other code or tools;
in this case the resolution must be rebased to immediately follow the commit that introduced the bug.

Pull requests will be rebased onto master before merged (not fast-forwarded onto master).

Every pull request will be reviewed by another member before merging.
The reviewer will use the review checklist in the pull request template to evaluate the pull request.


[DuplicateRecordFields]: https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/glasgow_exts.html#duplicate-record-fields
[NamedFieldPuns]: https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/glasgow_exts.html#extension-NamedFieldPuns

[hindent]: https://github.com/commercialhaskell/hindent
[semantics]: https://github.com/kframework/kore/blob/master/docs/semantics-of-k.pdf
[stack]: https://docs.haskellstack.org
