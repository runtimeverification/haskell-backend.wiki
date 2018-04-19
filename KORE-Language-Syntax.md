*** The following is outdated ***
Please refer to the Semantics of K document, Section 9, for a concrete syntax of the Kore language.
The document can be found in `docs/` directory.

K is a moving target, being continuously extended and improved.
KORE is the stable fragment of K which is rich enough to allow translations from K or from extensions of K to KORE without any semantic loss.
From a mathematical viewpoint, KORE is K: that is, we are only concerned with giving semantics to KORE, because the semantics of K can be obtained at no loss by translation to KORE.
Below is the *official* syntax of KORE.
Each K tool is expected to support this syntax.
If you are a user of K and find any deviation from the syntax below in any tool, no matter how minor, please let us know immediately.
If you are a K tool developer and decided to deviate from the syntax below in your tool, then you should make sure that you explicitly mention the variant of K for which you developed your tool, because it is certainly not compliant with the official K framework.

### Grammar

```
Definition = Attributes Set{Module}     //Set{X} and List{X} are described below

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
RegEx3 == <Strings>   // Java-style string literals, enclosed in quotes
```

In the grammar above, `List{X}` is a special non-terminal corresponding to possibly empty comma-separated lists of `X` words (trivial to define in any syntax formalism).
`Set{X}`, on the other hand, is a special non-terminal corresponding to possibly empty space-separated sets of `X` words.
Syntactically, there is no difference between the two (except for the separator), but KORE tools may choose to implement them differently.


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

3) Both `List{X}` and `Set{X}` translate to `Seq[X]`.
An alternative could be to translate `Set{X}` to `Set[X]`.
However, in the end it has been decided to not do so, for two reasons.
First, there are tools for K that are expected to work with any implementation of KORE using exclusively the KORE interface and not relying on any additional API provided by any specific implementation, at the same time also expected to maintain the order of modules or sentences in modules: Latex/PDF/HTML poster generators, IDE plugins for KORE, KORE transformation/refactoring tools, etc.
So `Set[X]` would need to be extended with an order anyway (e.g., like `SortedSet[X]` does), which would just impose more requirements on implementations.
Second, a more substantial consistency checker needs to be implemented anyway for KORE definitions, ensuring that different modules have different names, all imported modules are declared, symbols defined in a module have different names from those imported with other modules, etc.
So `Set[X]` instead of `Seq[X]` does not make a big difference in terms of enforcing definition consistency anyway.

With the above, the grammar production
```
Pattern = \and(Pattern,Pattern)
```
yields the Scala code:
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
Finally,
```
Module = module ModuleName Set{Sentence} endmodule Attributes
```
yields:
```
trait Module {
  def name: ModuleName
  def sentences: Seq[Sentence]
  def att: Attributes
}
object Module {
  def unapply(arg: Module): Option[(ModuleName, Seq[Sentence], Attributes)]
    = Some(arg.name, arg.sentences, arg.att)
}
...
def Module(name: ModuleName, sentences: Seq[Sentence], att: Attributes): Module
```
