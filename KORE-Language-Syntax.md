```
Definition = Attributes Module*
Module = module ModuleName Sentence* endmodule Attributes
Sentence = import ModuleName Attributes
    | syntax Sort Attributes                     // SortDeclaration
    | syntax Sort ::= Symbol(Sort,*) Attributes  // SymbolDeclaration
    | rule Pattern Attributes
    | axiom Pattern Attributes
Attributes = [ Pattern,* ]

Pattern = Variable
    | Symbol(Pattern,*)  // Application
    | Symbol(String)     // DomainValue
    | \top()
    | \bottom()
    | \and(Pattern,Pattern)
    | \or(Pattern,Pattern)
    | \not(Pattern)
    | \implies(Pattern,Pattern)
    | \exists(Variable,Pattern)
    | \forall(Variable,Pattern)
    | \next(Pattern)
    | \rewrite(Pattern,Pattern)
    | \equals(Pattern,Pattern)
Variable = Name:Sort

ModuleName = [A-Z][A-Z0-9-]*
Sort = Name
Name = Symbol
Symbol = [a-zA-Z0-9.@#$%^_-]+ | ` [^`]* `
```

In the above grammar, `X,*` means a (possibly empty) list of `X`s separated by comma(`,`).
