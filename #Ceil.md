# `#Ceil`

`#Ceil( φ )` is the Matching Logic predicate that is `#True` if pattern `φ` is defined (matches any values) and `#False` otherwise.
From this definition, it follows that:

```
(1)    φ = φ #And #Ceil( φ )  // φ is any pattern
(2)    #Ceil( P ) = P  // P is any Matching Logic predicate (#Ceil, #Equals, etc.)
```

We also emphasize this important fact about symbols:

```
(3)   #Ceil( σ(φ₁, φ₂, ...) ) #Implies #Ceil( φ₁ ) #And #Ceil( φ₂ ) #And ...  // σ is any symbol
```

Note that (3) is written with `#Implies` because the symbol may not be defined at all points,
i.e. it may not be total.
Total functions are usually given the attribute `functional`, which implies a rule:

```
(3')  #Ceil( σ(φ₁, φ₂, ...) ) #Equals #Ceil( φ₁ ) #And #Ceil( φ₂ ) #And ...  // σ is a total symbol
```

Constructors are generally `functional`.

Matching Logic element variables are singular (matching exactly one value),
so unifying a variable `X` with a term `foo()` introduces a condition `#Ceil( foo() )`.
If this happens when unifying the left-hand side of a rule with the configuration,
then `#Ceil( foo() )` becomes a requirement to apply the rule.
Writing rules with element variables on the left-hand side ensures that proofs do not rewrite after infeasible states.
(By the principle _ex falso quodlibet_, an infeasible state satisfies any claim.)
Recall that the backend splits the configuration on the rule's requirements:

1. the state where the requirement holds, so the rule applies (`#Ceil( foo() )` etc.)
2. the state where the requirement does not hold, so the rule does not apply (`#Not( #Ceil( foo() ) )` etc.)

Usually, the `#Not #Ceil( foo() )` case needs to be refuted, or the proof becomes stuck.
This case can often be refuted by applying statement (1) above to the configuration and using statement (3) to recurse through the cells of the configuration.
The backend applies this formula to the left-hand side of the claim when checking the final implication,
introducing `#Ceil(left-hand side)` into the side condition at the top level.
The implication check happens at each step before applying any rules, to avoid rewriting any part of the left-hand side which has already reached the terminal configuration.
Because rule application happens later in each proof step, the right-hand side of a rule will not have `#Ceil` applied until the start of the next proof step.
When `foo()` appears in the left-hand term, the `#Ceil(left-hand side)` will contradict the `#Not #Ceil( foo() )`
so that the claim is shown to hold by the principle _ex falso quodlibet_.

If and only if `foo()` cannot be evaluated directly and does not appear as a sub-term of the left-hand side of the claim,
it may be necessary to add a rule or rules that define `#Ceil( foo() )` so that `#Not( #Ceil( foo() ) )` can be refuted by other conditions on the claim.
However, it is very unusual for this to actually be necessary and the user should do so _only_ after submitting a bug report.
