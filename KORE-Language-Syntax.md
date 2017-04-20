```
Definition = Attributes Module*

Module = module ModuleName Sentence* endmodule Attributes

Sentence =  import ModuleName Attributes
          | syntax Sort Attributes                           //SortDeclaration
          | syntax Sort ::= Symbol(Sort,*) Attributes        //SymbolDeclaration
          | rule Pattern Attributes
          | axiom Pattern Attributes

Attributes = [ Pattern,* ]

Pattern =  Variable
         | Symbol(Pattern,*)                                 //Application
         | Symbol(Value)                                     //DomainValue
         | \top()
         | \bottom()
         | \and(Pattern, Pattern)
         | \or(Pattern, Pattern)
         | \not(Pattern)
         | \implies(Pattern, Pattern)
         | \exists(Variable, Pattern)
         | \forall(Variable, Pattern)
         | \next(Pattern)
         | \rewrite(Pattern, Pattern)
         | \equals(Pattern, Pattern)

Variable =  Name:Sort                                        //SortedVariable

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
