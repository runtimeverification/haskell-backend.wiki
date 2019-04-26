## Rename

* **Rename** [Kore/AST/Pure.hs:92](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L92) `PurePattern` to `Step.TermLike` and `Parser.Pattern` (Rationale: The parser and stepper operate on different representations of a Kore pattern, and the `ASTVerifier` takes one into the other. Using separate pattern types lets each domain change independently.)
* **Rename** [Kore/Step/Pattern.hs:66](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Pattern.hs#L66) `StepPattern` to `Step.TermLike` (Rationale: It is usually a term, or something like a term. We should be able to use it unqualified in the `Step` tree because it is the only term-like type used there.)
* **Rename** [Kore/Step/Representation/ExpandedPattern.hs:64](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/ExpandedPattern.hs#L64) `ExpandedPattern` to `Step.Pattern` (Rationale: It is the primary type of pattern used in program execution. We should be able to use it unqualified in `Step` because it is *the* pattern type.)

The following are justified in terms of the names above:

* **Rename** [Kore/AST/Pure.hs:331](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L331) ConcretePurePattern following plan for `PurePattern`
* **Rename** [Kore/AST/Common.hs:1141](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1141) `Pattern` to `PatternF` (Rationale: This is the "base functor" of the pattern types, and base functors are traditionally named this way.)
* **Rename** [Kore/Step/Representation/Predicated.hs:54](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/Predicated.hs#L54) `Predicated` to `Conditional` (Rationale: Following the renaming of `PredicateSubstitution` above.)
* **Rename** [Kore/Annotation/Valid.hs:31](https://github.com/kframework/kore/tree/master/kore/src/Kore/Annotation/Valid.hs#L31) `Valid` to `Kore.Attribute.Pattern.Pattern` (Rationale: Import qualified as `Attribute.Pattern`; these are attributes of patterns.)
* **Rename** [Kore/AST/Sentence.hs:889](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L889) `VerifiedPureDefinition` to `VerifiedDefinition`
* **Rename** [Kore/AST/Sentence.hs:887](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L887) `VerifiedPureModule` to `VerifiedModule`
* **Rename** [Kore/AST/Sentence.hs:876](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L876) `VerifiedPureSentence` to `VerifiedSentence`
* **Rename** [Kore/AST/Sentence.hs:842](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L842) `VerifiedPureSentenceAlias` to `VerifiedSentenceAlias`
* **Rename** [Kore/AST/Sentence.hs:855](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L855) `VerifiedPureSentenceAxiom` to `VerifiedSentenceAxiom`
* **Rename** [Kore/AST/Sentence.hs:868](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L868) `VerifiedPureSentenceHook` to `VerifiedSentenceHook`
* **Rename** [Kore/AST/Sentence.hs:847](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L847) `VerifiedPureSentenceImport` to `VerifiedSentenceImport`
* **Rename** [Kore/AST/Sentence.hs:860](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L860) `VerifiedPureSentenceSort` to `VerifiedSentenceSort`
* **Rename** [Kore/AST/Sentence.hs:834](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L834) `VerifiedPureSentenceSymbol` to `VerifiedSentenceSymbol`
* **Rename** [Kore/Step/Simplification/Data.hs:306](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L306) `StepPatternSimplifier` to `TermSimplifier`

We have not reached an agreement on a new name for the following, but we agree they should be renamed:

* [Kore/Step/Representation/PredicateSubstitution.hs:37](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/PredicateSubstitution.hs#L37) `PredicateSubstitution`

## Unclassified

* [Kore/Step/Axiom/EvaluationStrategy.hs:76](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/EvaluationStrategy.hs#L76) AcceptsMultipleResults
* [Kore/Step/Representation/MultiAnd.hs:73](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/MultiAnd.hs#L73) AndBool
* [Kore/ASTHelpers.hs:37](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTHelpers.hs#L37) ApplicationSorts
* [Kore/AST/Identifier.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Identifier.hs#L58) AstLocation
* [Kore/AST/AstWithLocation.hs:26](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/AstWithLocation.hs#L26) AstWithLocation
* [Kore/Step/Axiom/Data.hs:154](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Data.hs#L154) AttemptedAxiom
* [Kore/Step/Axiom/Data.hs:111](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Data.hs#L111) AttemptedAxiomResults
* [Kore/ASTVerifier/AttributesVerifier.hs:35](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/AttributesVerifier.hs#L35) AttributesVerification
* [Kore/Step/Axiom/Identifier.hs:42](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Identifier.hs#L42) AxiomIdentifier
* [Kore/Repl/Data.hs:43](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Data.hs#L43) AxiomIndex
* [Kore/Step/Rule.hs:61](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Rule.hs#L61) AxiomPatternError
* [Kore/Step/Simplification/Data.hs:110](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L110) BranchT
* [Kore/Builtin.hs:72](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin.hs#L72) Builtin
* [Kore/Builtin/List.hs:152](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/List.hs#L152) Builtin
* [Kore/Builtin/Map.hs:169](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Map.hs#L169) Builtin
* [Kore/Builtin/Set.hs:175](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Set.hs#L175) Builtin
* [Kore/Domain/Builtin.hs:263](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L263) Builtin
* [Kore/Step/Axiom/Data.hs:79](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Data.hs#L79) BuiltinAndAxiomSimplifier
* [Kore/Step/Axiom/Data.hs:106](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Data.hs#L106) BuiltinAndAxiomSimplifierMap
* [Kore/Parser/CharDict.hs:22](https://github.com/kframework/kore/tree/master/kore/src/Kore/Parser/CharDict.hs#L22) CharDict
* [Kore/Parser/CharSet.hs:23](https://github.com/kframework/kore/tree/master/kore/src/Kore/Parser/CharSet.hs#L23) CharSet
* [Kore/Step/Strategy.hs:224](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Strategy.hs#L224) ChildNode
* [Kore/AST/BuildersImpl.hs:21](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/BuildersImpl.hs#L21) ChildSort
* [Kore/Repl/Data.hs:47](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Data.hs#L47) ClaimIndex
* [Kore/Unification/Error.hs:37](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Error.hs#L37) ClashReason
* [Kore/Step/Axiom/Data.hs:165](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Axiom/Data.hs#L165) CommonAttemptedAxiom
* [Kore/Step/Representation/ExpandedPattern.hs:69](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/ExpandedPattern.hs#L69) CommonExpandedPattern
* [Kore/Domain/External.hs:74](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/External.hs#L74) CommonExternalPattern
* [Kore/Step/Representation/OrOfExpandedPattern.hs:65](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L65) CommonOrOfExpandedPattern
* [Kore/Step/Representation/OrOfExpandedPattern.hs:71](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L71) CommonOrOfPredicateSubstitution
* [Kore/Predicate/Predicate.hs:107](https://github.com/kframework/kore/tree/master/kore/src/Kore/Predicate/Predicate.hs#L107) CommonPredicate
* [Kore/Step/Representation/PredicateSubstitution.hs:40](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/PredicateSubstitution.hs#L40) CommonPredicateSubstitution
* [Kore/OnePath/Step.hs:161](https://github.com/kframework/kore/tree/master/kore/src/Kore/OnePath/Step.hs#L161) CommonStrategyPattern
* [Kore/AST/Common.hs:191](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L191) Concrete
* [Kore/Exec.hs:95](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L95) Config
* [Kore/Step/Search.hs:83](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Search.hs#L83) Config
* SMT.hs:76 Config
* [Kore/Step/PatternAttributesError.hs:46](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/PatternAttributesError.hs#L46) ConstructorLikeError
* [Kore/ASTVerifier/PatternVerifier.hs:72](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/PatternVerifier.hs#L72) Context
* [Kore/Debug.hs:93](https://github.com/kframework/kore/tree/master/kore/src/Kore/Debug.hs#L93) DebugArg
* [Kore/Debug.hs:83](https://github.com/kframework/kore/tree/master/kore/src/Kore/Debug.hs#L83) DebugPlace
* [Kore/Debug.hs:100](https://github.com/kframework/kore/tree/master/kore/src/Kore/Debug.hs#L100) DebugResult
* [Kore/ASTVerifier/PatternVerifier.hs:61](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/PatternVerifier.hs#L61) DeclaredVariables
* [Kore/Domain/Class.hs:21](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Class.hs#L21) Domain
* [Kore/Builtin/Builtin.hs:185](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L185) DomainValueVerifier
* [Kore/Builtin/Builtin.hs:189](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L189) DomainValueVerifiers
* [Kore/Step/Simplification/Data.hs:188](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L188) Environment
* [Kore/Exec.hs:104](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L104) Equality
* [Kore/Step/Rule.hs:92](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Rule.hs#L92) EqualityRule
* [Kore/Error.hs:33](https://github.com/kframework/kore/tree/master/kore/src/Kore/Error.hs#L33) Error
* [Kore/Exec.hs:119](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L119) Execution
* [Kore/Exec.hs:106](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L106) ExecutionGraph
* [Kore/Repl/Data.hs:137](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Data.hs#L137) ExecutionGraph
* [Kore/Step/Strategy.hs:215](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Strategy.hs#L215) ExecutionGraph
* [Kore/Step/Simplification/Application.hs:45](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Application.hs#L45) ExpandedApplication
* [Kore/Domain/External.hs:38](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/External.hs#L38) External
* [Kore/AST/Identifier.hs:40](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Identifier.hs#L40) FileLocation
* [Kore/ASTPrettyPrint.hs:68](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTPrettyPrint.hs#L68) Flags
* [Kore/Variables/Fresh.hs:35](https://github.com/kframework/kore/tree/master/kore/src/Kore/Variables/Fresh.hs#L35) FreshVariable
* [Kore/Builtin/Builtin.hs:145](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L145) Function
* [Kore/Step/PatternAttributesError.hs:24](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/PatternAttributesError.hs#L24) FunctionError
* [Kore/Builtin/Builtin.hs:784](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L784) FunctionImplementation
* [Kore/Step/PatternAttributesError.hs:35](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/PatternAttributesError.hs#L35) FunctionalError
* [Kore/Predicate/Predicate.hs:84](https://github.com/kframework/kore/tree/master/kore/src/Kore/Predicate/Predicate.hs#L84) GenericPredicate
* [Kore/Step/Simplification/Exists.hs:305](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Exists.hs#L305) Global
* [Kore/IndexedModule/Resolvers.hs:114](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/Resolvers.hs#L114) HeadType
* [Kore/Builtin/Builtin.hs:147](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L147) HookedSortDescription
* [Kore/AST/Identifier.hs:101](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Identifier.hs#L101) Id
* [Kore/Parser/Lexeme.hs:150](https://github.com/kframework/kore/tree/master/kore/src/Kore/Parser/Lexeme.hs#L150) IdKeywordParsing
* [Kore/IndexedModule/IndexedModule.hs:338](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L338) ImplicitIndexedModule
* [Kore/IndexedModule/IndexedModule.hs:77](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L77) IndexModuleError
* [Kore/IndexedModule/IndexedModule.hs:95](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L95) IndexedModule
* [Kore/Exec.hs:110](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L110) Initialized
* [Kore/Domain/Builtin.hs:240](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L240) InternalBool
* [Kore/Domain/Builtin.hs:219](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L219) InternalInt
* [Kore/Domain/Builtin.hs:140](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L140) InternalList
* [Kore/Domain/Builtin.hs:94](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L94) InternalMap
* [Kore/Domain/Builtin.hs:184](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L184) InternalSet
* [Kore/Domain/Builtin.hs:70](https://github.com/kframework/kore/tree/master/kore/src/Kore/Domain/Builtin.hs#L70) Key
* [Kore/Logger/Output.hs:67](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger/Output.hs#L67) KoreLogOptions
* [Kore/Logger/Output.hs:56](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger/Output.hs#L56) KoreLogType
* Data/Limit.hs:27 Limit
* [Kore/Attribute/Location.hs:32](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Location.hs#L32) LineColumn
* [Kore/Step/Simplification/Exists.hs:304](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Exists.hs#L304) Local
* [Kore/Attribute/Location.hs:39](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Location.hs#L39) Location
* [Kore/Logger.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger.hs#L58) LogMessage
* [Kore/Logger/Output.hs:75](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger/Output.hs#L75) LogMessageWithTimestamp
* SimpleSMT.hs:1066 Logger
* [Kore/AST/Common.hs:234](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L234) MLPatternType
* [Kore/IndexedModule/MetadataTools.hs:35](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/MetadataTools.hs#L35) MetadataTools
* [Kore/Step/Representation/MultiAnd.hs:42](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/MultiAnd.hs#L42) MultiAnd
* [Kore/Step/Representation/MultiOr.hs:61](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/MultiOr.hs#L61) MultiOr
* [Kore/Repl/Interpreter.hs:255](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Interpreter.hs#L255) NodeStates
* [Kore/Attribute/Null.hs:26](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Null.hs#L26) Null
* [Kore/Step/Representation/MultiOr.hs:90](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/MultiOr.hs#L90) OrBool
* [Kore/Step/Representation/OrOfExpandedPattern.hs:49](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L49) OrOfExpandedPattern
* [Kore/Step/Representation/OrOfExpandedPattern.hs:59](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L59) OrOfPredicate
* [Kore/Step/Representation/OrOfExpandedPattern.hs:54](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L54) OrOfPredicateSubstitution
* [Kore/Step/Representation/OrOfExpandedPattern.hs:43](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Representation/OrOfExpandedPattern.hs#L43) OrOfPredicated
* [Kore/Attribute/Parser.hs:79](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Parser.hs#L79) ParseAttributes
* [Kore/Attribute/Parser.hs:75](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Parser.hs#L75) ParseError
* [Kore/AST/Pure.hs:335](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L335) ParsedPurePattern
* [Kore/Attribute/Parser.hs:77](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Parser.hs#L77) Parser
* [Kore/Builtin/Builtin.hs:143](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L143) Parser
* [Kore/Parser/ParserUtils.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Parser/ParserUtils.hs#L27) Parser
* [Kore/Repl/Parser.hs:26](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Parser.hs#L26) Parser
* SimpleSMT.hs:259 Parser
* [Kore/Step/PatternAttributes.hs:111](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/PatternAttributes.hs#L111) PartialPatternProof
* [Kore/ASTVerifier/PatternVerifier.hs:83](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/PatternVerifier.hs#L83) PatternVerifier
* [Kore/Step/Substitution.hs:61](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Substitution.hs#L61) PredicateSubstitutionMerger
* [Kore/Step/Substitution.hs:61](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Substitution.hs#L61) PredicateSubstitutionMerger
* [Kore/Step/Simplification/Data.hs:330](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L330) PredicateSubstitutionSimplifier
* [Kore/ASTPrettyPrint.hs:73](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTPrettyPrint.hs#L73) PrettyPrint
* [Kore/OnePath/Step.hs:74](https://github.com/kframework/kore/tree/master/kore/src/Kore/OnePath/Step.hs#L74) Prim
* [Kore/Step.hs:70](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step.hs#L70) Prim
* Text/IndentingPrinter.hs:23 PrinterOutput
* [Kore/Attribute/ProductionID.hs:31](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/ProductionID.hs#L31) ProductionID
* [Kore/Exec.hs:98](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L98) Proof
* [Kore/Step/Rule.hs:112](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Rule.hs#L112) QualifiedAxiomPattern
* [Kore/Repl/Data.hs:53](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Data.hs#L53) ReplCommand
* [Kore/Repl/Interpreter.hs:95](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Interpreter.hs#L95) ReplM
* [Kore/Repl/Data.hs:143](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Data.hs#L143) ReplState
* [Kore/Step/Step.hs:125](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Step.hs#L125) Result
* SimpleSMT.hs:201 Result
* [Kore/AST/BuildersImpl.hs:22](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/BuildersImpl.hs#L22) ResultSort
* [Kore/Step/Step.hs:144](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Step.hs#L144) Results
* [Kore/Step/Rule.hs:66](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Rule.hs#L66) RulePattern
* SMT.hs:117 SMT
* [Kore/Step/SMT/Sorts.hs:81](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/SMT/Sorts.hs#L81) SMTConstructor
* [Kore/Step/SMT/Sorts.hs:88](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/SMT/Sorts.hs#L88) SMTDataType
* [Kore/Logger.hs:52](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger.hs#L52) Scope
* [Kore/Step/Search.hs:71](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Search.hs#L71) SearchType
* [Kore/AST/Sentence.hs:197](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L197) SentenceAlias
* [Kore/AST/Sentence.hs:348](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L348) SentenceAxiom
* [Kore/AST/Sentence.hs:397](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L397) SentenceHook
* [Kore/AST/Sentence.hs:296](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L296) SentenceImport
* [Kore/AST/Sentence.hs:319](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L319) SentenceSort
* [Kore/AST/Sentence.hs:242](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L242) SentenceSymbol
* [Kore/AST/Sentence.hs:600](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L600) SentenceSymbolOrAlias
* [Kore/Parser/ParserImpl.hs:877](https://github.com/kframework/kore/tree/master/kore/src/Kore/Parser/ParserImpl.hs#L877) SentenceType
* [Kore/Logger.hs:38](https://github.com/kframework/kore/tree/master/kore/src/Kore/Logger.hs#L38) Severity
* [Kore/Step/Simplification/Data.hs:78](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L78) SimplificationProof
* [Kore/Step/Simplification/AndTerms.hs:87](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L87) SimplificationTarget
* [Kore/Step/Simplification/AndTerms.hs:87](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L87) SimplificationTarget
* [Kore/Step/Simplification/Data.hs:73](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L73) SimplificationType
* [Kore/Step/Simplification/Data.hs:200](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/Data.hs#L200) Simplifier
* SimpleSMT.hs:308 Solver
* [Kore/Sort.hs:63](https://github.com/kframework/kore/tree/master/kore/src/Kore/Sort.hs#L63) SortActual
* [Kore/Builtin/Builtin.hs:150](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L150) SortDeclVerifier
* [Kore/Builtin/Builtin.hs:167](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L167) SortDeclVerifiers
* [Kore/IndexedModule/IndexedModule.hs:74](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L74) SortDescription
* [Kore/Step/Simplification/AndTerms.hs:1153](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L1153) SortInjectionMatch
* [Kore/Step/Simplification/AndTerms.hs:1153](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L1153) SortInjectionMatch
* [Kore/Step/Simplification/AndTerms.hs:1161](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L1161) SortInjectionSimplification
* [Kore/Step/Simplification/AndTerms.hs:1161](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L1161) SortInjectionSimplification
* [Kore/Builtin/Builtin.hs:159](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L159) SortVerifier
* [Kore/AST/Common.hs:214](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L214) SortedVariable
* [Kore/Step/Error.hs:26](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Error.hs#L26) StepError
* [Kore/Step/Proof.hs:34](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Proof.hs#L34) StepProof
* [Kore/Step/Proof.hs:60](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Proof.hs#L60) StepProofAtom
* [Kore/Repl/Interpreter.hs:573](https://github.com/kframework/kore/tree/master/kore/src/Kore/Repl/Interpreter.hs#L573) StepResult
* [Kore/Attribute/Symbol.hs:108](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Symbol.hs#L108) StepperAttributes
* [Kore/Step/Strategy.hs:78](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Strategy.hs#L78) Strategy
* [Kore/OnePath/Step.hs:132](https://github.com/kframework/kore/tree/master/kore/src/Kore/OnePath/Step.hs#L132) StrategyPattern
* Text/IndentingPrinter.hs:28 StringPrinter
* [Kore/Unification/Substitution.hs:48](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Substitution.hs#L48) Substitution
* [Kore/Unification/Error.hs:46](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Error.hs#L46) SubstitutionError
* Data/Sup.hs:32 Sup
* [Kore/AST/Common.hs:96](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L96) SymbolOrAlias
* [Kore/Builtin/Builtin.hs:169](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L169) SymbolVerifier
* [Kore/Builtin/Builtin.hs:179](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L179) SymbolVerifiers
* [Kore/Variables/Target.hs:36](https://github.com/kframework/kore/tree/master/kore/src/Kore/Variables/Target.hs#L36) Target
* [Kore/Step/Simplification/AndTerms.hs:89](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L89) TermSimplifier
* [Kore/Step/Simplification/AndTerms.hs:89](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L89) TermSimplifier
* [Kore/Step/Simplification/AndTerms.hs:604](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L604) TermTransformation
* [Kore/Step/Simplification/AndTerms.hs:604](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L604) TermTransformation
* [Kore/Step/Simplification/AndTerms.hs:623](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L623) TermTransformationOld
* [Kore/Step/Simplification/AndTerms.hs:623](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Simplification/AndTerms.hs#L623) TermTransformationOld
* SMT.hs:72 TimeOut
* [Kore/TopBottom.hs:32](https://github.com/kframework/kore/tree/master/kore/src/Kore/TopBottom.hs#L32) TopBottom
* Data/Graph/TopologicalSort.hs:19 ToplogicalSortCycles
* [Kore/Step/PatternAttributesError.hs:54](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/PatternAttributesError.hs#L54) TotalError
* [Kore/Step/Transition.hs:50](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Transition.hs#L50) TransitionT
* [Kore/Step/SMT/Translate.hs:262](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/SMT/Translate.hs#L262) Translator
* [Kore/Unification/Error.hs:34](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Error.hs#L34) UnificationError
* [Kore/Unification/Error.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Error.hs#L27) UnificationOrSubstitutionError
* [Kore/Step/Step.hs:89](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Step.hs#L89) UnificationProcedure
* [Kore/Unification/Data.hs:31](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unification/Data.hs#L31) UnificationProof
* [Kore/ASTVerifier/SentenceVerifier.hs:52](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/SentenceVerifier.hs#L52) UnparameterizedId
* [Kore/Unparser.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/Unparser.hs#L58) Unparse
* [Kore/Step/SMT/Translate.hs:260](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/SMT/Translate.hs#L260) VarContext
* [Kore/Step/Proof.hs:79](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Proof.hs#L79) VariableRenaming
* [Kore/IndexedModule/IndexedModule.hs:248](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L248) VerifiedModule
* [Kore/Builtin/Builtin.hs:194](https://github.com/kframework/kore/tree/master/kore/src/Kore/Builtin/Builtin.hs#L194) Verifiers
* [Kore/ASTVerifier/Error.hs:15](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/Error.hs#L15) VerifyError
* [Kore/ASTVerifier/Error.hs:18](https://github.com/kframework/kore/tree/master/kore/src/Kore/ASTVerifier/Error.hs#L18) VerifySuccess


## Remove 

* **Remove** [Kore/AST/Sentence.hs:640](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L640) AsSentence
* ~~**Remove** [Kore/AST/Kore.hs:436](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L436) CommonKorePattern~~
* ~~**Remove** [Kore/MetaML/AST.hs:62](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L62) CommonMetaPattern~~
* **Remove** [Kore/AST/Pure.hs:327](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L327) CommonPurePattern
* ~~**Remove** [Kore/AST/Pure.hs:489](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L489) CommonPurePatternStub~~
* **Remove** [Kore/Step/Pattern.hs:69](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Pattern.hs#L69) CommonStepPattern
* **Remove** [Kore/AST/MetaOrObject.hs:83](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L83) EqMetaOrObject
* **Remove** [Kore/AST/MetaOrObject.hs:51](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L51) IsMetaOrObject
* ~~**Remove** [Kore/AST/Sentence.hs:742](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L742) KoreDefinition~~
* **Remove** [Kore/IndexedModule/IndexedModule.hs:342](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L342) KoreImplicitIndexedModule
* **Remove** [Kore/IndexedModule/IndexedModule.hs:245](https://github.com/kframework/kore/tree/master/kore/src/Kore/IndexedModule/IndexedModule.hs#L245) KoreIndexedModule
* ~~**Remove** [Kore/AST/Sentence.hs:740](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L740) KoreModule~~
* ~~**Remove** [Kore/AST/Kore.hs:198](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L198) KorePattern~~
* ~~**Remove** [Kore/AST/Sentence.hs:700](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L700) KoreSentence~~
* ~~**Remove** [Kore/AST/Sentence.hs:645](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L645) KoreSentenceAlias~~
* ~~**Remove** [Kore/AST/Sentence.hs:663](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L663) KoreSentenceAxiom~~
* ~~**Remove** [Kore/AST/Sentence.hs:676](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L676) KoreSentenceHook~~
* ~~**Remove** [Kore/AST/Sentence.hs:657](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L657) KoreSentenceImport~~
* ~~**Remove** [Kore/AST/Sentence.hs:670](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L670) KoreSentenceSort~~
* ~~**Remove** [Kore/AST/Sentence.hs:651](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L651) KoreSentenceSymbol~~
* ~~**Remove** Data/Map/Class.hs:13 MapClass~~
* **Remove** [Kore/AST/MetaOrObject.hs:43](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L43) Meta
* **Remove** [Kore/Sort.hs:127](https://github.com/kframework/kore/tree/master/kore/src/Kore/Sort.hs#L127) MetaBasicSortType
* ~~**Remove** [Kore/MetaML/AST.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L58) MetaDefinition~~
* ~~**Remove** [Kore/MetaML/AST.hs:40](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L40) MetaMLPattern~~
* ~~**Remove** [Kore/MetaML/AST.hs:55](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L55) MetaModule~~
* **Remove** [Kore/AST/MetaOrObject.hs:64](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L64) MetaOrObject
* ~~**Remove** [Kore/MetaML/AST.hs:72](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L72) MetaPatternStub~~
* ~~**Remove** [Kore/MetaML/AST.hs:52](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L52) MetaSentence~~
* ~~**Remove** [Kore/MetaML/AST.hs:45](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L45) MetaSentenceAlias~~
* ~~**Remove** [Kore/MetaML/AST.hs:43](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L43) MetaSentenceAxiom~~
* ~~**Remove** [Kore/MetaML/AST.hs:49](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L49) MetaSentenceImport~~
* ~~**Remove** [Kore/MetaML/AST.hs:47](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L47) MetaSentenceSymbol~~
* **Remove** [Kore/Sort.hs:138](https://github.com/kframework/kore/tree/master/kore/src/Kore/Sort.hs#L138) MetaSortType
* **Remove** [Kore/Annotation/Null.hs:19](https://github.com/kframework/kore/tree/master/kore/src/Kore/Annotation/Null.hs#L19) `Null`, replace with `Kore.Attribute.Null.Null`.
* **Remove** [Kore/AST/MetaOrObject.hs:48](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L48) Object
* **Remove** [Kore/AST/MetaOrObject.hs:84](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L84) `OrdMetaOrObject`
* ~~**Remove** [Kore/MetaML/AST.hs:69](https://github.com/kframework/kore/tree/master/kore/src/Kore/MetaML/AST.hs#L69) `PatternMetaType`~~
* ~~**Remove** [Kore/AST/Common.hs:1295](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1295) `PatternStub`~~
* **Remove** [Kore/AST/Sentence.hs:980](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L980) `PureDefinition`
* **Remove** [Kore/AST/Sentence.hs:977](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L977) `PureModule`
* ~~**Remove** [Kore/AST/Pure.hs:482](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L482) `PurePatternStub`~~
* **Remove** [Kore/AST/Sentence.hs:829](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L829) `PureSentence`
* **Remove** [Kore/AST/Sentence.hs:814](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L814) `PureSentenceAlias`
* **Remove** [Kore/AST/Sentence.hs:810](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L810) `PureSentenceAxiom`
* **Remove** [Kore/AST/Sentence.hs:826](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L826) `PureSentenceHook`
* **Remove** [Kore/AST/Sentence.hs:822](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L822) `PureSentenceImport`
* **Remove** [Kore/AST/Sentence.hs:818](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L818) `PureSentenceSymbol`
* **Remove** [Kore/AST/MetaOrObject.hs:82](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L82) ShowMetaOrObject
* ~~**Remove** [Kore/AST/Common.hs:1276](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1276) SortedPattern~~
* ~~**Remove** [Kore/AST/MetaOrObject.hs:79](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/MetaOrObject.hs#L79) Unified~~
* ~~**Remove** [Kore/AST/Kore.hs:84](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L84) UnifiedPattern~~
* **Remove** [Kore/AST/Common.hs:1348](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1348) UnifiedPatternInterface
* **Remove** [Kore/Step/Step.hs:121](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Step.hs#L121) UnifiedRule
* ~~**Remove** [Kore/AST/Sentence.hs:683](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L683) UnifiedSentence~~
* ~~**Remove** [Kore/AST/Kore.hs:444](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L444) UnifiedSort~~
* ~~**Remove** [Kore/AST/Kore.hs:443](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L443) UnifiedSortVariable~~
* ~~**Remove** [Kore/AST/Sentence.hs:707](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L707) VerifiedKoreDefinition~~
* ~~**Remove** [Kore/AST/Sentence.hs:705](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L705) VerifiedKoreModule~~
* ~~**Remove** [Kore/AST/Kore.hs:440](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Kore.hs#L440) VerifiedKorePattern~~
* ~~**Remove** [Kore/AST/Sentence.hs:702](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L702) VerifiedKoreSentence~~
* ~~**Remove** [Kore/AST/Sentence.hs:647](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L647) VerifiedKoreSentenceAlias~~
* ~~**Remove** [Kore/AST/Sentence.hs:665](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L665) VerifiedKoreSentenceAxiom~~
* ~~**Remove** [Kore/AST/Sentence.hs:678](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L678) VerifiedKoreSentenceHook~~
* ~~**Remove** [Kore/AST/Sentence.hs:659](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L659) VerifiedKoreSentenceImport~~
* ~~**Remove** [Kore/AST/Sentence.hs:672](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L672) VerifiedKoreSentenceSort~~
* ~~**Remove** [Kore/AST/Sentence.hs:653](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L653) VerifiedKoreSentenceSymbol~~
* **Remove** [Kore/AST/Pure.hs:339](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Pure.hs#L339) `VerifiedPurePattern`
* ~~**Remove** [Kore/Proof/Functional.hs:80](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Functional.hs#L80) ConstructorLikeProof~~
* ~~**Remove** [Kore/Proof/Functional.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Functional.hs#L58) FunctionProof~~
* ~~**Remove** [Kore/Proof/Functional.hs:32](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Functional.hs#L32) FunctionalProof~~
* ~~**Remove** [Kore/Proof/Proof.hs:127](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L127) LargeRule~~
* ~~**Remove** [Kore/Proof/LineBasedProof.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/LineBasedProof.hs#L58) LineBasedProof~~
* ~~**Remove** [Kore/Proof/Proof.hs:116](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L116) Path~~
* ~~**Remove** [Kore/Proof/Proof.hs:120](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L120) Proof~~
* ~~**Remove** [Kore/Proof/Proof.hs:101](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L101) Prop~~
* ~~**Remove** [Kore/Proof/Proof.hs:93](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L93) PropF~~
* ~~**Remove** [Kore/Proof/Proof.hs:78](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L78) Term~~
* ~~**Remove** [Kore/Proof/Functional.hs:71](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Functional.hs#L71) TotalProof~~
* ~~**Remove** [Kore/Proof/Unification.hs:86](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Unification.hs#L86) UnificationError~~
* **Remove** [Kore/Proof/Value.hs:74](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Value.hs#L74) Value
* **Remove** [Kore/Proof/Value.hs:50](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Value.hs#L50) ValueF
* ~~**Remove** [Kore/Proof/Proof.hs:80](https://github.com/kframework/kore/tree/master/kore/src/Kore/Proof/Proof.hs#L80) Var~~
~~* **Rename** [Kore/Step/Pattern.hs:71](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Pattern.hs#L71) ConcreteStepPattern following plan for `StepPattern`~~

## Retained

* ~~[Kore/AST/Sentence.hs:157](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L157) Alias~~
* ~~[Kore/AST/Common.hs:308](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L308) And~~
* ~~[Kore/AST/Common.hs:356](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L356) Application~~
* ~~[Kore/Attribute/Assoc.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Assoc.hs#L28) Assoc~~
* ~~[Kore/AST/Sentence.hs:176](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L176) Attributes~~
* ~~[Kore/Attribute/Axiom.hs:58](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Axiom.hs#L58) Axiom~~
* ~~[Kore/Attribute/Function.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Function.hs#L27) Function~~
* ~~[Kore/Attribute/Functional.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Functional.hs#L28) Functional~~
* ~~[Kore/OnePath/Verification.hs:128](https://github.com/kframework/kore/tree/master/kore/src/Kore/OnePath/Verification.hs#L128) Axiom~~
* ~~[Kore/AST/Common.hs:404](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L404) Bottom~~
* ~~[Kore/AST/Common.hs:445](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L445) Ceil~~
* ~~[Kore/AST/Common.hs:79](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L79) CharLiteral~~
* ~~[Kore/OnePath/Verification.hs:116](https://github.com/kframework/kore/tree/master/kore/src/Kore/OnePath/Verification.hs#L116) Claim~~
* ~~[Kore/Attribute/Comm.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Comm.hs#L28) Comm~~
* ~~[Kore/Attribute/Sort/Concat/Concat.hs:23](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Sort/Concat/Concat.hs#L23) Concat~~
* ~~[Kore/Attribute/Axiom/Concrete.hs:29](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Axiom/Concrete.hs#L29) Concrete~~
* ~~[Kore/Attribute/Axiom/Constructor.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Axiom/Constructor.hs#L28) Constructor~~
* ~~[Kore/Attribute/Constructor.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Constructor.hs#L27) Constructor~~
* ~~Control/Monad/Counter.hs:53 Counter~~
* ~~Control/Monad/Counter.hs:57 CounterT~~
* ~~[Kore/AST/Sentence.hs:584](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L584) Definition~~
* ~~[Kore/AST/Common.hs:497](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L497) DomainValue~~
* ~~[Kore/Attribute/Sort/Element/Element.hs:23](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Sort/Element/Element.hs#L23) Element~~
* ~~[Kore/AST/Common.hs:546](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L546) Equals~~
* ~~[Kore/AST/Common.hs:602](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L602) Exists~~
* ~~[Kore/AST/Common.hs:657](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L657) Floor~~
* ~~[Kore/AST/Common.hs:705](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L705) Forall~~
* ~~[Kore/Attribute/HeatCool.hs:31](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/HeatCool.hs#L31) HeatCool~~
* ~~[Kore/Attribute/Hook/Hook.hs:32](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Hook/Hook.hs#L32) Hook~~
* ~~[Kore/Attribute/Idem.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Idem.hs#L28) Idem~~
* ~~[Kore/AST/Common.hs:758](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L758) Iff~~
* ~~[Kore/AST/Common.hs:806](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L806) Implies~~
* ~~[Kore/AST/Common.hs:859](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L859) In~~
* ~~[Kore/Attribute/Injective.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Injective.hs#L28) Injective~~
* ~~[Kore/Attribute/Label.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Label.hs#L28) Label~~
* ~~ListT.hs:68 ListT~~
* ~~[Kore/AST/Sentence.hs:548](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L548) Module~~
* ~~[Kore/AST/Sentence.hs:275](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L275) ModuleName~~
* ~~Control/Monad/Counter.hs:126 MonadCounter~~
* ~~SMT.hs:121 MonadSMT~~
* ~~[Kore/AST/Common.hs:915](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L915) Next~~
* ~~[Kore/AST/Common.hs:962](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L962) Not~~
* ~~[Kore/AST/Common.hs:1009](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1009) Or~~
* ~~[Kore/Attribute/Overload.hs:26](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Overload.hs#L26) Overload~~
* ~~[Kore/Predicate/Predicate.hs:102](https://github.com/kframework/kore/tree/master/kore/src/Kore/Predicate/Predicate.hs#L102) Predicate~~
* ~~[Kore/Exec.hs:101](https://github.com/kframework/kore/tree/master/kore/src/Kore/Exec.hs#L101) Rewrite~~
* ~~[Kore/Step/Rule.hs:98](https://github.com/kframework/kore/tree/master/kore/src/Kore/Step/Rule.hs#L98) RewriteRule~~
* ~~[Kore/AST/Common.hs:1058](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1058) Rewrites~~
* ~~SimpleSMT.hs:215 SExpr~~
* ~~[Kore/AST/Sentence.hs:424](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L424) Sentence~~
* ~~[Kore/Attribute/Simplification.hs:38](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Simplification.hs#L38) Simplification~~
* ~~[Kore/Attribute/SmtLemma.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/SmtLemma.hs#L27) SmtLemma~~
* ~~[Kore/Attribute/Smtlib/Smthook.hs:39](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Smtlib/Smthook.hs#L39) Smthook~~
* ~~[Kore/Attribute/Smtlib/Smtlib.hs:44](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Smtlib/Smtlib.hs#L44) Smtlib~~
* ~~[Kore/Attribute/Sort.hs:35](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Sort.hs#L35) Sort~~
* ~~[Kore/Sort.hs:84](https://github.com/kframework/kore/tree/master/kore/src/Kore/Sort.hs#L84) Sort~~
* ~~[Kore/Attribute/SortInjection.hs:27](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/SortInjection.hs#L27) SortInjection~~
* ~~[Kore/Sort.hs:45](https://github.com/kframework/kore/tree/master/kore/src/Kore/Sort.hs#L45) SortVariable~~
* ~~[Kore/Attribute/Source.hs:31](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Source.hs#L31) Source~~
* ~~[Kore/Attribute/SourceLocation.hs:37](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/SourceLocation.hs#L37) SourceLocation~~
* ~~[Kore/AST/Common.hs:66](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L66) StringLiteral~~
* ~~[Kore/Attribute/Location.hs:81](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Location.hs#L81) StringParser~~
* ~~[Kore/Attribute/Source.hs:72](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Source.hs#L72) StringParser~~
* ~~[Kore/Attribute/Subsort.hs:22](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Subsort.hs#L22) Subsort~~
* ~~[Kore/Attribute/Subsort.hs:30](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Subsort.hs#L30) Subsorts~~
* ~~[Kore/AST/Sentence.hs:124](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Sentence.hs#L124) Symbol~~
* ~~[Kore/Attribute/Symbol.hs:89](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Symbol.hs#L89) Symbol~~
* ~~[Kore/AST/Common.hs:1106](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L1106) Top~~
* ~~[Kore/Attribute/Trusted.hs:32](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Trusted.hs#L32) Trusted~~
* ~~[Kore/Attribute/Axiom/Unit.hs:28](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Axiom/Unit.hs#L28) Unit~~
* ~~[Kore/Attribute/Sort/Unit/Unit.hs:23](https://github.com/kframework/kore/tree/master/kore/src/Kore/Attribute/Sort/Unit/Unit.hs#L23) Unit~~
* ~~SimpleSMT.hs:207 Value~~
* ~~[Kore/AST/Common.hs:131](https://github.com/kframework/kore/tree/master/kore/src/Kore/AST/Common.hs#L131) Variable~~