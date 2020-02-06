## Code style

This style guide has Johan Tibell’s style guide as a base, with some changes, some of which can be found in the Cardano and Serokell styles.

Generally, err by making the code more readable rather than shorter/easier to write.

### Formatting

#### Line Length

The maximum line length is 100 columns, with lines exceeding 80 columns discouraged.
In very rare cases exceeding 100 columns makes sense (e.g. long URLs in comments) so it is not strictly forbidden,
but it it strongly discouraged.

*Rationale*: We need a line limit because there are no reasonable ways to work with code written on very long lines. Also, in many cases, developers have their own setup that tries to optimize the available space (e.g. editors side-by-side) and it would be bad to ask developers to change their setup to work with each other’s code, and working with the lowest common denominator is also bad. It is less important if the line length is 80 characters or 100, it should probably be based on how many lines would actually reach 100 characters while still being readable, and on how important it is for developer setups, but we don’t have that data. We should pick a value and stick with it.

#### Line splitting

When a construct that is composed of multiple subparts needs to be split, either because it goes over the line length, or because it becomes too complex, we should either put all the subparts on the next line, or put each on its own line

```.hs
sayHello =
    singleLineFunction argument1 argument2 argument3

sayHello =
    twoLineFunction
        argument1 argument2 argument3

sayHello =
    multiLineFunction
        Argument1
        Argument2
        Argument3

putValueInState
    :: MonadIO m
    => UserState
    -> Maybe Int
    -> AppConfig
    -> (Int -> m ())
    -> m ()
```

Note that combining the lines is strongly discouraged, unless the subparts are simple (e.g. composed of a single identifier) and, at the same time, there are multiple similar tuples with clear meaning, e.g. coordinates. Maybe other cases also, use your judgement

```.hs
-- Good:
triangle
    x1 y1
    x2 y2
    x3 y3
  =
    [ (x1, y1)
    , (x2, y2)
    , (x3, y3)]

-- Bad:
personData
    name address
    phone
  =
    (name, address, phone)
```

Prefer when splitting a structure, prefer also splitting the included structures. E.g. the following just looks bad and is hard to follow:

```.hs
something =
    function1 (function2 (function3 (function4
        (function5 (function6 value)))))
```

But this cannot be a hard rule and the code used in the example above may need some refactoring anyway.

#### Special cases

##### Instances

Format instances like this:

```
instance (constraints) => Class Type

instance (long-constraints-that-fit-on-a-line)
    => Class Type

instance
    ( constraints
    , one
    , per
    , line
    ) => Class Type
```

##### Operators

When splitting expressions formed of multiple applications of the same operator, split before the operator and prefer putting each term on its own line, indented at the same level as the first term, e.g.

```.hs
something =
    function1
    $ function2
    $ function3
    $ function4
    $ function5
    $ function6 value
```

Sometimes it may make sense to group them (string concatenation usually is a good example), but, unless there is a reason other than saving vertical space, they should go each on its own line.

*Exception*: When the expression can be broken in only two lines, you don’t need to put each item on its own line, but you should indent the second line, e.g.

```.hs
something =
    function1 $ function2 $ function3 $ function4
        $ function5 $ function6 value
```

*Rationale*: Putting the operator at the start of a line allows people to easily see that this is the continuation of an expression. Putting each term on its own line allows easier identification of expression parts.

##### Function arguments

Always split complex function arguments into multiple lines (both when calling and when defining functions).
`=` in function declarations.
If the entire function can’t fit with its name and body on the same line, split the line after `=`, e.g.

```.hs
sayHello =
    singleLineFunction argument1 argument2 argument3
```

*Exceptions*: do, short statements ending in ‘do’ like ‘runST $ do’, and simple statements ending in ‘of’ (e.g. case <simple thing> of) can be put on the same line as the ‘=’ sign.

```.hs
sayHello = do
    name <- getLine
    putStrLn $ greeting name
```

##### `case` statements

Use the same rule for `->` in case statements as for ‘=’ in function declarations.

##### `do` blocks

Breaking the line before `do` is not required after `=`, `->`, `then`, `else`, `runST` and other simple constructs.

#### Indentation

Tabs are illegal. Use spaces for indenting.

Indent everything with multiples of 4 spaces, unless specified otherwise.

```.hs
sayHello :: IO ()
sayHello = do
    name <- getLine
    putStrLn $ greeting name

sayHello
    :: veryLongTypeName -> IO ()
sayHello = do
    name <- getLine
    putStrLn $ greeting name
data HttpException
    = InvalidStatusCode Int
    | MissingContentHeader
data Person = Person
    { firstName :: !String  -- ^ First name
    , lastName  :: !String  -- ^ Last name
    , age       :: !Int     -- ^ Age
    } deriving (Eq, Show)
```

*Rationale*: Using consistent indentation makes it easier to work with most editors. Using 2 spaces would also work in most cases, but we have the half-indentation exceptions below and a one-space indentation would not fulfill its purpose of making code structure obvious. 8 spaces is too wasteful. Anything other than `2^k` would not be a round number and programmers like round numbers.

##### `do` blocks
When it becomes hard to follow what is a top-level statement in a `do`, consider refactoring your code. However, there are cases when refactoring is not the best solution, in which case you can use the following:

```.hs
do {
; name <- getLine
; putStrLn $ greeting name
}
```

Note that:
- This should be used rarely.
- `do` is by itself on a line.
- This should not be used for two nested `do` statements at the same time, i.e. the following is not allowed since it is assumed that the do statements are already long and hard to follow, and having to check the indentation level of a semicolon would not help.
```.hs
do {
; name <- getLine
; something
    Do {
    ; something-else
    }
}
```

##### Half-indentation

`where`, `=`, and guards sit between blocks of text with different meaning, so those blocks should be separated visually. However, when, e.g., a function’s arguments sit on their own line(s), they have the same indentation level as the function’s body. Putting the ‘=’ on its own line, with half indentation, solves this problem.

###### `where`

Indent the `where` keyword two spaces to set it apart from the rest of the code and indent the definitions in a `where` clause 2 spaces. Example:

```.hs
sayHello :: IO ()
sayHello = do
    name <- getLine
    putStrLn $ greeting name
  where
    greeting name = "Hello, " ++ name ++ "!"
```

###### `=`

Put `=` signs in function definitions on their own line, indented 2 spaces, whenever they are not on the same line as the function name. Examples:

```.hs
putValueInState
    userState
    mValue@(Just x)
    Config{..}  -- { should go after ctor name without space
    valueModificator
  = do
    <code goes here>

eightyCharsFunctionName
    :: Bool
eightyCharsFunctionName
  =
    someOtherFunction
```

###### Guards

Guards are always on their own line and indented two spaces, similar to `=` above. The `=` should be on the same line as `|`; consider giving names to long conditions in a `where` clause, not only to keep the code style cleaner, but more importantly to make the code easier to understand. If the body following `=` is short enough, it can remain on the same line; otherwise, it should be on the next line indented two spaces from the guard.

```.hs
branchingFunction a b
  | a == b = shortFunctionBody
  | someComplexCondition =
    veryLongFunctionBodyExceedingColumnWidth
  | otherwise = _
  where
    someComplexCondition = _
```



##### `if`

`then` and `else` should be indented 4 spaces, as everything else.

```.hs
-- May be used anywhere:
foo =
    if ...
        then ...
        else ...

-- Recommended at the top level of a function or as a case branch,
-- but forbidden elsewhere:
foo =
    if ...
    then ...
    else ...
```

*Rationale*: When the `if` statement has other neighbors on the same level, `then` and `else` should be separated visually from them. When there are no such neighbors (e.g. function body made of a single `if`), we could allow having them on the same level as the `if`, but for consistency, we will not. There is one extra special case (looks nice and horizontal space is important), when the function body could be written as

```.hs
foo = if …
      then …
      else …
```

But that depends on the discussion(s) below.

##### Lists, tuples, records, parenthesized expressions with operators

Align the commas to the open brace/parenthesis, the closing parenthesis/brace should sit on its own line, align the components (the first may be misaligned if the operator size is greater than 3):

```.hs
exceptions =
    [ InvalidStatusCode
    , MissingContentHeader
    , InternalServerError
    ]
exceptions =
    ( InvalidStatusCode
    , MissingContentHeader
    , InternalServerError
    )
data Person = Person
    { firstName :: !String  -- ^ First name
    , lastName  :: !String  -- ^ Last name
    , age       :: !Int     -- ^ Age
    } deriving (Eq, Show)
data Person =
    Person
    { firstName :: !String  -- ^ First name
    , lastName  :: !String  -- ^ Last name
    , age       :: !Int     -- ^ Age
    } deriving (Eq, Show)
exceptions =
    (  InvalidStatusCode
    ++ MissingContentHeader
    ++ InternalServerError
    )
exceptions =
    ( InvalidStatusCode
    `seq` MissingContentHeader
    `seq` InternalServerError
    )
```

#### Export Lists
Format export lists as follows:

```.hs
module Data.Set
    (
      -- * The @Set@ type
      Set
    , empty
    , singleton

      -- * Querying
    , member
    ) where
```

#### Top-level module contents

Top-level module contents should not be indented, although they are contained in a structure (the module).

#### Function signatures

It is allowed to put the `::` in a function signature after the function name and align everything with it when that generates fewer lines than moving the `::` on a new line.

```.hs
send :: Socket      -- ^ Connected socket
     -> ByteString  -- ^ Data to send
     -> IO Int      -- ^ Bytes sent
```

#### `case`

Indent the alternatives of a `case` statement by 4 spaces.

```.hs
-- Preferred when case is not at the top level of a function:
foobar =
    case something of
        Just j  -> foo
        Nothing -> bar

-- May be used at the top level of a function:
foobar = case something of
    Just j  -> foo
    Nothing -> bar
```

#### `data` declarations

Put each constructor on a separate line and indent 4 spaces, e.g.

```.hs
data Tree a
    = Branch !a !(Tree a) !(Tree a)
    | Leaf
```

### Blank Lines

Top-level definitions must be separated by one blank line.

Do not put blank lines between a type signature and its definition.

One blank line may be used between functions in a type class instance if the bodies are large.
One blank line may also be used to separated definitions in a `where` clause.

`import` statements must be separated into groups with one blank line (see below).

One blank line may be used between a definition and its `where` clause.

### Whitespace

Surround binary operators with a single space on either side. Use your better judgement for the insertion of spaces around arithmetic operators but always be consistent about whitespace on either side of a binary operator.

Do not insert a space after a lambda. *Exception*: when required with `BangPatterns`.

No whitespace at the end of a line because it messes up code navigation. As an example, one may press the ‘end’ key to go to the end of a line. Without whitespace, the destination is predictable, so one can directly start typing after that. With spaces, one first has to check where the cursor, then navigate to the semantic end-of-line and start typing.

### Pragmas

Put pragmas immediately following the function they apply to. Example:

```.hs
id :: a -> a
id x = x
{-# INLINE id #-}
```

In the case of data type definitions you must put the pragma before the type it applies to. Example:

```.hs
data Array e = Array
    {-# UNPACK #-} !Int
    !ByteArray
```

### Hanging Lambdas

You may or may not indent the code following a "hanging" lambda. Use your judgement. Some examples:

```.hs
bar :: IO ()
bar =
    forM_ [1, 2, 3] $ \n -> do
        putStrLn "Here comes a number!"
        print n

foo :: IO ()
foo = alloca 10 $ \a ->
      alloca 20 $ \b ->
      cFunction a b
```

### `if`-`then`-`else` clauses

Generally, guards and pattern matches should be preferred over `if`-`then`-`else` clauses, where possible. Short clauses should usually be put on a single line (when line length allows it).

When the condition of an `if` statement becomes complex, consider extracting parts of it as a `let`/`where` variable.

When combining multiple simple conditions with logical connectives usually it’s fine to have longer expressions, especially if there aren’t many operators on top of each other (e.g. `and(.. or(.. and(...) ..) ...)`).

When the condition is a function call, and it does not fit on one line, consider extracting it; when it does not fit on two lines, strongly consider extracting it.

### `case` clauses

Case expressions should be short, preferably the `case expression of` part should fit on its own line. If it does not fit, you should probably extract it in a `let`/`where` block. This is more important than the similar requirement for `if` conditions because the matched patterns are harder to identify visually than the `then` and `else` keywords.

If you must have expressions that are longer than one line, the `case` keyword should be preceded only by whitespace and the `of` keyword should be on its own line, aligned with the `case`. This should be very rare. Example:

```.hs
-- prefer extracting the expression.
case
    forWhateverReasonIMustDo
        aLongFunctionCall
        here
of
    Branch1 -> something
    Branch 2 -> somethingElse
```

### Imports

Imports should be grouped in the following order:

1. Imported prelude (`Prelude` or `Prelude.Kore`)
1. Imports from third-party testing libraries
1. Imports from the standard library and other third-party libraries
1. Imports from the local library
1. Imports from the local executable (application or test suite)

Put a blank line between each group of imports. The imports in each group should be sorted alphabetically, by module name.

Always use explicit import lists or qualified imports for standard and third party-libraries. This makes the code more robust against changes in these libraries. *Exception*: The Prelude. Prefer doing the same for local imports. This makes it easier to find the definition of a symbol.

## Naming
Use camel case (e.g. functionName) when naming functions and upper camel case (e.g. DataType) when naming data types.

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
