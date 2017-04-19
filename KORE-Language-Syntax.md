```
Definition = Attributes Module*

Module = module ModuleName Sentence* endmodule Attributes

Sentence =  Import
          | SortDeclaration
          | SymbolDeclaration
          | Rule
          | Axiom

Import             = import ModuleName Attributes
SortDeclaration    = syntax Sort Attributes
SymbolDeclaration  = syntax Sort ::= Symbol(Sort,*) Attributes
Rule               = rule Pattern Attributes
Axiom              = axiom Pattern Attributes

Attributes = [ Pattern,* ]

Pattern =  Variable
         | Application
         | DomainValue
         | Top
         | Bottom
         | And
         | Or
         | Not
         | Implies
         | Exists
         | ForAll
         | Next
         | Rewrite
         | Equals

Variable    = Name:Sort
Application = Symbol(Pattern,*)
DomainValue = Symbol(Value)
Top         = \top()
Bottom      = \bottom()
And         = \and()
Or          = \or()
Not         = \not(Pattern)
Implies     = \implies(Pattern, Pattern)
Exists      = \exists(Variable, Pattern)
ForAll      = \forall(Variable, Pattern)
Next        = \next(pattern)
Rewrite     = \rewrite(Pattern, Pattern)
Equals      = \equals(Pattern, Pattern)

ModuleName = RegEx1
Sort       = RegEx2
Name       = RegEx2
Symbol     = RegEx2
Value      = RegEx3

RegEx1 == [A-Z][A-Z0-9-]*
RegEx2 == [a-zA-Z0-9.@#$%^_-]+ | ` [^`]* `
RegEx3 == .*
```

In the above grammar, `X,*` means a (possibly empty) list of `X`s separated by comma(`,`).
Also, `.*` means any string.
