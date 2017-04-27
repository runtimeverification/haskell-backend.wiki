K is a moving target, being continuously extended and improved.
KORE is the stable fragment of K which is rich enough to allow translations from K or from extensions of K to KORE without any semantic loss.
From a mathematical viewpoint, KORE is K: that is, we are only concerned with giving semantics to KORE, because the semantics of K can be obtained at no loss by translation to KORE.
Below is the *official* syntax of KORE.
Each K tool is expected to support this syntax.
If you are a user of K and find any deviation from the syntax below in any tool, no matter how minor, please let us know immediately.
If you are a K tool developer and decided to deviate from the syntax below in your tool, then you should make sure that you explicitly mention the variant of K for which you developed your tool, because it is certainly not compliant to the official K framework.

### Grammar

```
Definition = Attributes Set{Module}                          //Set{X} and List{X} are described below

Module = module ModuleName Set{Sentence} endmodule Attributes

Sentence =  import ModuleName Attributes
          | syntax Sort Attributes                           //SortDeclaration
          | syntax Sort ::= Symbol(List{Sort}) Attributes    //SymbolDeclaration
          | rule Pattern Attributes
          | axiom Pattern Attributes

Attributes = [ List{Pattern} ]

Pattern =  Variable
         | Symbol(List{Pattern})                             //Application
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
RegEx3 == [.]*
```

In the grammar above, `List{X}` is a special non-terminal corresponding to possibly empty comma-separated lists of `X` words (trivial to define in any syntax formalism).
`Set{X}`, on the other hand, is a special non-terminal corresponding to possibly empty space-separated sets of `X` words.
Syntactically, there is no difference between the two (except for the separator).
Also, `[.]*` means any string.

### Corresponding Scala Translation

We followed the following rules to translate the KORE syntax to Scala (ADD LINK TO CODE):

1) Each production `N = prod(N1,...,Nk)` yields an extractor trait extending the result sort and a companion object for matching purposes:
```
trait Prod extends N {
  val n1 : N1
  ...
  val nk : Nk
}
object Prod {
    def unapply(arg: Prod): Option[(N1,...,Nk)] = Some(arg.n1, ..., arg.nk)
}
```
as well as a builder:
```
  def Prod(n1: N1, ..., nk: Nk): N
```

2) Each subsort production `N = M` yields a trait extension relation:
```
trait M extends N
```

3) `List{X}` translates to `Seq[X]` and `Set{X}` to `Set[X]`.

With these, 
```
Pattern = \and(Pattern,Pattern)
```
yields:
```
  trait And extends Pattern {
    val _1: Pattern
    val _2: Pattern
  }
  object And {
    def unapply(arg: And): Option[(Pattern, Pattern)] = Some(arg._1, arg._2)
  }
...
def And(p: Pattern, q: Pattern): Pattern
```
Similarly, 
```
  Pattern = Variable
  Variable = Name:Sort
```
yields:
```
  trait Variable extends Pattern
  trait SortedVariable extends Variable {
    val name: Name
    val sort: Sort
  }
  object SortedVariable {
    def unapply(arg: Variable): Option[(Name, Sort)] = Some(arg.name, arg.sort)
  }
...
def SortedVariable(name: Name, sort: Sort): Variable  // Variable, not Pattern!
```
