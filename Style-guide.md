## Formatting

We use [Fourmolu](https://github.com/parsonsmatt/fourmolu) and [EditorConfig](https://editorconfig.org/) to enforce style.
If you do not format your code before you open a pull request,
it will be formatted for you automatically.

Lines of code usually should not exceed 80 columns.
In exceptional circumstances, lines may be as long as 100 columns.
_Rationale_: A limit is needed so that developers can reasonably work on two units side-by-side.
The 80 column limit is a common figure that affords most developers ample space.
If a block of code is difficult to fit within that limit,
it should probably be refactored anyway.

No whitespace at the end of a line because it messes up code navigation. As an example, one may press the ‘end’ key to go to the end of a line. Without whitespace, the destination is predictable, so one can directly start typing after that. With spaces, one first has to check where the cursor, then navigate to the semantic end-of-line and start typing.

Put top-level pragmas immediately following the relevant declaration:

```.hs
id :: a -> a
id x = x
{-# INLINE id #-}
```

Import declarations are sorted alphabetically.
Imports are _not_ grouped because this interferes with tools that manage them automatically.

Use CamelCase names, except in the test suite where prefixes (e.g. `test_`) have a special meaning.

Do not use prefixes on exported names to replace namespaces unless that helps readability. Even then, consider using a separate import with an appropriate alias. As an example, ‘delay’ below is a generic name, which may be harder to understand locally, so you should provide some local disambiguation.

```.hs
-- BAD:
import SomeModule
f nc = NetworkConfig.delay nc

-- BAD:
import SomeModule
f NetworkConfig {..} = delay

-- BAD:
import SomeModule as Something
f nc = Something.delay nc

-- GOOD (separate import for the struct):
import SomeModule as NetworkConfig (NetworkConfig(..))
f nc = NetworkConfig.delay nc

-- GOOD:
import SomeModule
f NetworkConfig { delay } = delay
```

However, be mindful of the fact that a generic name like `delay` is harder to understand without context.

For readability reasons, don't capitalize all letters when using an abbreviation. For example, write `HttpServer` instead of `HTTPServer`. *Exception*: Two letter abbreviations which are the entire name, e.g. `IO`. Prefer using full names instead of abbreviations when the abbreviation is not obvious.

Don't use short names like `n`, `sk`, `f` unless their meaning is clear from context (function name, types, other variables, etc.).

### Modules

Use singular when naming modules e.g. use `Data.Map` and `Data.ByteString.Internal` instead of `Data.Maps` and `Data.ByteString.Internals`.

Put test cases and helpers for a module in a module with the corresponding name under the `Test` module hierarchy, i.e. put tests for a module `Data.Foo` in `Test.Data.Foo`.

### Records

If `data` type has only one constructor then this data type name should be same as constructor name (also applies to `newtype`).

```.hs
data User = User Int String
```

Field name for newtype should start with either `get` or `un` followed by type name. For wrappers with monadic semantic it should start with `run`.

```.hs
newtype Coin = Coin { getCoin :: Int }
```

There are two options available for field names inside record data types, both are allowed:

1. Use the `DuplicateRecordFields` extension to allow for duplicate field names and do not use unqualified field names as getters.
```.hs
data NetworkConfig = NetworkConfig
    { delay :: Microsecond
    , port  :: Word
    }

f nc = delay nc -- not allowed
f NetworkConfig { delay } = delay  -- NamedFieldPuns: better

-- verbose, but also good
f NetworkConfig { delay = specificName } = specificName 

-- In case of ambiguity, to replace the prefixes below:
import {- not necessarily qualified -} SomeModule as NetworkConfig (NetworkConfig(..))
f nc = NetworkConfig.delay nc  -- allowed: named import
```
1. Prefix field names with the full type name, in which case you’re allowed to use them as getters. *Deprecated*: This should be used only when interacting with existing code.
```.hs
data NetworkConfig = NetworkConfig
    { networkConfigDelay :: Microsecond
    , networkConfigPort  :: Word
    }

f nc = (networkConfigDelay nc)  -- allowed, but deprecated
```

## Test coverage

New features should include appropriate test coverage.
Significant changes to existing features should maintain or improve test coverage.

User-facing messages should have a test case.

## Documentation

### Semantics

All changes to Kore must be documented in [The Semantics of K][semantics].

### API

#### Punctuation

Write proper sentences; start with a capital letter and use proper punctuation.

#### Top-Level Definitions

Comment every top-level function--particularly exported functions--with Haddock syntax, including arguments when not fully obvious.
Also provide a type signature for exported top-level functions (preferably, for all functions).
Comment every exported data type.

#### Functions

```.hs
-- | Send a message on a socket.  The socket must be in a connected
-- state.  Returns the number of bytes sent.  Applications are
-- responsible for ensuring that all data has been sent.
send :: Socket      -- ^ Connected socket
     -> ByteString  -- ^ Data to send
     -> IO Int      -- ^ Bytes sent
```

For functions the documentation should give enough information to apply the function without looking at the function's definition.

#### Data types

```.hs
-- | Bla bla bla.
data Person = Person
    { age  :: !Int     -- ^ Age
    , name :: !String  -- ^ First name
    }
```

For fields that require longer comments format them like so:

```.hs
data Record = Record
    { -- | This is a very very very long comment that is split over
      -- multiple lines.
      field1 :: !Text

      -- | This is a second very very very long comment that is split
      -- over multiple lines.
    , field2 :: !Int
    }
```

#### End-of-line Comments

Separate end-of-line comments from the code using 2 spaces. Prefer aligning comments for data type definitions. Some examples:

```.hs
data Parser = Parser
    !Int         -- Current position
    !ByteString  -- Remaining input

foo :: Int -> Int
foo n = salt * 32 + 9
  where
    salt = 453645243  -- Magic hash salt.
```

#### Links

Use in-line links economically. You are encouraged to add links for API names. It is not necessary to add links for all API names in a Haddock comment. We therefore recommend adding a link to an API name if:
- The user might actually want to click on it for more information (in your judgment), and
- Only for the first occurrence of each API name in the comment (don't bother repeating a link)

## Writing code

### Laziness

By default, use strict data types and lazy functions.

#### Data types

Constructor fields should be strict, unless there's an explicit reason to make them lazy (for example, recursive data types). When using non-strict fields, you should try to use product types instead of record types. This avoids many common pitfalls caused by too much laziness and reduces the number of brain cycles the programmer has to spend thinking about evaluation order.

```.hs
-- Good
data Point = Point
    { pointX :: !Double  -- ^ X coordinate
    , pointY :: !Double  -- ^ Y coordinate
    }

-- Bad
data Point = Point
    { pointX :: Double  -- ^ X coordinate
    , pointY :: Double  -- ^ Y coordinate
    }
```

Additionally, unpacking simple fields often improves performance and reduces memory usage:

```.hs
data Point = Point
    { pointX :: {-# UNPACK #-} !Double  -- ^ X coordinate
    , pointY :: {-# UNPACK #-} !Double  -- ^ Y coordinate
    }
```

As an alternative to the `UNPACK` pragma, you can put
```.hs
{-# OPTIONS_GHC -funbox-strict-fields #-}
```
at the top of the file. Including this flag in the file itself instead of e.g. in the Cabal file is preferable as the optimization will be applied even if someone compiles the file using other means (i.e. the optimization is attached to the source code it belongs to).

Note that `-funbox-strict-fields` applies to all strict fields, not just small fields (e.g. `Double` or `Int`). Use `NOUNPACK` to selectively opt-out for the unpacking enabled by `-funbox-strict-fields`.

### Functions

Have function arguments be lazy unless you explicitly need them to be strict.

The most common case when you need strict function arguments is in recursion with an accumulator:

```.hs
mysum :: [Int] -> Int
mysum = go 0
  where
    go !acc []    = acc
    go acc (x:xs) = go (acc + x) xs
```

### Point-free style
Avoid over-using point-free style. For example, this is hard to read:

```.hs
-- Bad:
f = (g .) . h
```

### Sum, product, and record types

Do not mix sum and record types. Prefer using record types instead of raw product types. Do not make product types where there could be any reasonable ambiguity about what the arguments mean. Do not make product types where it’s not clear what the arguments mean, regardless of ambiguity.

```.hs
-- Bad:
data Exists = Exists Sort Sort Variable Pattern

-- non-commutative operator, non-obvious operand order.
-- sum expression from lower_limit to upper_limit
data Sum = Sum Exp Exp Exp

-- non-commutative operator, non-obvious operand order,
-- non-obvious operand meaning (i.e. many people wouldn't think
-- about the d(exp) part as being part of the integral).
-- integrate expression from lower_limit to upper_limit d(expression)
data Integral = Integral Exp Exp Exp Exp

-- Acceptable:
data Exists = Exists PatternSort VariableSort Variable Pattern

-- commutative operator, ambiguity does not matter
data Add = Add Exp Exp
-- non-commutative operator, but really obvious operator order
-- that everyone knows.
data Div = Div Exp Exp
```

### `LANGUAGE` extensions

Write each LANGUAGE pragma on its own line, sort them alphabetically and align by max width among them:

```.hs
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE Rank2Types       #-}
{-# LANGUAGE TemplateHaskell  #-}
```

The following language extensions are enabled project-wide by default:

- `BangPatterns`
- `ConstraintKinds`
- `DataKinds`
- `DeriveDataTypeable`
- `DeriveFoldable`
- `DeriveFunctor`
- `DeriveGeneric`
- `DeriveTraversable`
- `DuplicateRecordFields`
- `ExistentialQuantification`
- `FlexibleContexts`
- `FlexibleInstances`
- `FunctionalDependencies`
- `GADTs`
- `GeneralizedNewtypeDeriving`
- `InstanceSigs`
- `KindSignatures`
- `LambdaCase`
- `MonoLocalBinds`
- `MultiParamTypeClasses`
- `NamedFieldPuns`
- `OverloadedStrings`
- `PatternSynonyms`
- `RankNTypes`
- `ScopedTypeVariables`
- `StandaloneDeriving`
- `TypeApplications`
- `TypeFamilies`
- `TypeSynonymInstances`
- `UndecidableInstances`
- `ViewPatterns`

The following language extensions may be enabled on a per-module basis:

- `AllowAmbiguousTypes`
- `PolyKinds`
- `TemplateHaskell`

### From

Use the class `From` to define (total) conversions between types.
For example,

```.hs
instance From String Text where
    from = Text.pack
```

Instances should be homomorphisms preserving some structure of the input.
If the preserved structure is not obvious, please document it.

Always use at least one type application or annotation with `from`.
*Rationale*: The signature of `from` is very generic and it is difficult to tell how it is being used when its type is inferred.
The following examples are all acceptable:

```.hs
-- acceptable: both types are explicit and adjacent to 'from'
toText :: String -> Text
toText = from

-- acceptable: uses type application
someFunction =
    let toText = from @String
    in _
```

## Pull requests

The history of a pull request should tell a reasonable story, rather than recording an exact history.
At the tip of the pull request, the build must succeed with the `--pedantic` Stack option,
i.e. with the `-Wall -Werror` GHC options.
All tests must pass at the tip of the pull request.

If a pull request introduces a bug that is later fixed in the same pull request,
the bug should be removed from history by squashing (using `git rebase`) its resolution into its introduction.
The `--fixup` option to `git commit` is useful for automatically squashing bugs.
A bug may be preserved in the pull request history if it is especially tricky or demonstrates a problem in other code or tools;
in this case the resolution must be rebased to immediately follow the commit that introduced the bug.

Pull requests will be rebased onto master before merged (not fast-forwarded) into master.

Every pull request will be reviewed by another member before merging.
The reviewer will use the review checklist in the pull request template to evaluate the pull request.


[DuplicateRecordFields]: https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/glasgow_exts.html#duplicate-record-fields
[NamedFieldPuns]: https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/glasgow_exts.html#extension-NamedFieldPuns

[haskell-lang]: https://www.haskell-lang.org
[semantics]: https://github.com/kframework/kore/blob/master/docs/semantics-of-k.pdf
[stack]: https://docs.haskellstack.org
[stackage]: https://www.stackage.org
