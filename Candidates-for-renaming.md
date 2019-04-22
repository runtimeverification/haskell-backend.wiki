Suggest using \~\~*word*\~\~ to ~~remove~~ ones that won't change.

## Rename

* **Rename** Kore/AST/Pure.hs:331 ConcretePurePattern following plan for `PurePattern`
* **Rename** Kore/Step/Pattern.hs:71 ConcreteStepPattern following plan for `StepPattern`
* **Rename** Kore/Step/Representation/ExpandedPattern.hs:64 `ExpandedPattern` to `Configuration` (Rationale: It's a program configuration in the K semantics.)
* **Rename** Kore/AST/Common.hs:1141 `Pattern` to `PatternF` (Rationale: This is the "base functor" of the pattern types, and base functors are traditionally named this way.)
* **Rename** Kore/Step/Representation/PredicateSubstitution.hs:37 `PredicateSubstitution` to `Unification.Condition` (Rationale: This is always some condition arising from unification. Use a qualified name outside of unification, allowing unqualified use inside unification, where it is the only species of `Condition` we are concerned with.)
* **Rename** Kore/Step/Representation/Predicated.hs:54 `Predicated` to `Conditional` (Rationale: Following the renaming of `PredicateSubstitution` above.)
* **Rename** Kore/AST/Pure.hs:92 `PurePattern` to `Step.Pattern` and `Parser.Pattern` (Rationale: The parser and stepper operate on different representations of a Kore pattern, and the `ASTVerifier` takes one into the other. Using separate pattern types lets each domain change independently.)
* **Rename** Kore/Step/Pattern.hs:66 `StepPattern` to `Step.Pattern` (Rationale: We should be able to use it unqualified in the `Step` tree because it is the only pattern type used there.)
* **Rename** Kore/Annotation/Valid.hs:31 `Valid` to `Kore.Attribute.Pattern.Pattern` (Rationale: Import qualified as `Attribute.Pattern`; these are attributes of patterns.)
* **Rename** Kore/AST/Sentence.hs:889 `VerifiedPureDefinition` to `VerifiedDefinition`
* **Rename** Kore/AST/Sentence.hs:887 `VerifiedPureModule` to `VerifiedModule`
* **Rename** Kore/AST/Sentence.hs:876 `VerifiedPureSentence` to `VerifiedSentence`
* **Rename** Kore/AST/Sentence.hs:842 `VerifiedPureSentenceAlias` to `VerifiedSentenceAlias`
* **Rename** Kore/AST/Sentence.hs:855 `VerifiedPureSentenceAxiom` to `VerifiedSentenceAxiom`
* **Rename** Kore/AST/Sentence.hs:868 `VerifiedPureSentenceHook` to `VerifiedSentenceHook`
* **Rename** Kore/AST/Sentence.hs:847 `VerifiedPureSentenceImport` to `VerifiedSentenceImport`
* **Rename** Kore/AST/Sentence.hs:860 `VerifiedPureSentenceSort` to `VerifiedSentenceSort`
* **Rename** Kore/AST/Sentence.hs:834 `VerifiedPureSentenceSymbol` to `VerifiedSentenceSymbol`

## Unclassified

* Kore/Step/Axiom/EvaluationStrategy.hs:76 AcceptsMultipleResults
* Kore/Step/Representation/MultiAnd.hs:73 AndBool
* Kore/ASTHelpers.hs:37 ApplicationSorts
* Kore/AST/Identifier.hs:58 AstLocation
* Kore/AST/AstWithLocation.hs:26 AstWithLocation
* Kore/Step/Axiom/Data.hs:154 AttemptedAxiom
* Kore/Step/Axiom/Data.hs:111 AttemptedAxiomResults
* Kore/ASTVerifier/AttributesVerifier.hs:35 AttributesVerification
* Kore/Step/Axiom/Identifier.hs:42 AxiomIdentifier
* Kore/Repl/Data.hs:43 AxiomIndex
* Kore/Step/Rule.hs:61 AxiomPatternError
* Kore/Step/Simplification/Data.hs:110 BranchT
* Kore/Builtin.hs:72 Builtin
* Kore/Builtin/List.hs:152 Builtin
* Kore/Builtin/Map.hs:169 Builtin
* Kore/Builtin/Set.hs:175 Builtin
* Kore/Domain/Builtin.hs:263 Builtin
* Kore/Step/Axiom/Data.hs:79 BuiltinAndAxiomSimplifier
* Kore/Step/Axiom/Data.hs:106 BuiltinAndAxiomSimplifierMap
* Kore/Parser/CharDict.hs:22 CharDict
* Kore/Parser/CharSet.hs:23 CharSet
* Kore/Step/Strategy.hs:224 ChildNode
* Kore/AST/BuildersImpl.hs:21 ChildSort
* Kore/Repl/Data.hs:47 ClaimIndex
* Kore/Unification/Error.hs:37 ClashReason
* Kore/Step/Axiom/Data.hs:165 CommonAttemptedAxiom
* Kore/Step/Representation/ExpandedPattern.hs:69 CommonExpandedPattern
* Kore/Domain/External.hs:74 CommonExternalPattern
* Kore/Step/Representation/OrOfExpandedPattern.hs:65 CommonOrOfExpandedPattern
* Kore/Step/Representation/OrOfExpandedPattern.hs:71 CommonOrOfPredicateSubstitution
* Kore/Predicate/Predicate.hs:107 CommonPredicate
* Kore/Step/Representation/PredicateSubstitution.hs:40 CommonPredicateSubstitution
* Kore/OnePath/Step.hs:161 CommonStrategyPattern
* Kore/AST/Common.hs:191 Concrete
* Kore/Exec.hs:95 Config
* Kore/Step/Search.hs:83 Config
* SMT.hs:76 Config
* Kore/Step/PatternAttributesError.hs:46 ConstructorLikeError
* Kore/Proof/Functional.hs:80 ConstructorLikeProof
* Kore/ASTVerifier/PatternVerifier.hs:72 Context
* Kore/Debug.hs:93 DebugArg
* Kore/Debug.hs:83 DebugPlace
* Kore/Debug.hs:100 DebugResult
* Kore/ASTVerifier/PatternVerifier.hs:61 DeclaredVariables
* Kore/Domain/Class.hs:21 Domain
* Kore/Builtin/Builtin.hs:185 DomainValueVerifier
* Kore/Builtin/Builtin.hs:189 DomainValueVerifiers
* Kore/Step/Simplification/Data.hs:188 Environment
* Kore/Exec.hs:104 Equality
* Kore/Step/Rule.hs:92 EqualityRule
* Kore/Error.hs:33 Error
* Kore/Exec.hs:119 Execution
* Kore/Exec.hs:106 ExecutionGraph
* Kore/Repl/Data.hs:137 ExecutionGraph
* Kore/Step/Strategy.hs:215 ExecutionGraph
* Kore/Step/Simplification/Application.hs:45 ExpandedApplication
* Kore/Domain/External.hs:38 External
* Kore/AST/Identifier.hs:40 FileLocation
* Kore/ASTPrettyPrint.hs:68 Flags
* Kore/Variables/Fresh.hs:35 FreshVariable
* Kore/Builtin/Builtin.hs:145 Function
* Kore/Step/PatternAttributesError.hs:24 FunctionError
* Kore/Builtin/Builtin.hs:784 FunctionImplementation
* Kore/Proof/Functional.hs:58 FunctionProof
* Kore/Step/PatternAttributesError.hs:35 FunctionalError
* Kore/Proof/Functional.hs:32 FunctionalProof
* Kore/Predicate/Predicate.hs:84 GenericPredicate
* Kore/Step/Simplification/Exists.hs:305 Global
* Kore/IndexedModule/Resolvers.hs:114 HeadType
* Kore/Builtin/Builtin.hs:147 HookedSortDescription
* Kore/AST/Identifier.hs:101 Id
* Kore/Parser/Lexeme.hs:150 IdKeywordParsing
* Kore/IndexedModule/IndexedModule.hs:338 ImplicitIndexedModule
* Kore/IndexedModule/IndexedModule.hs:77 IndexModuleError
* Kore/IndexedModule/IndexedModule.hs:95 IndexedModule
* Kore/Exec.hs:110 Initialized
* Kore/Domain/Builtin.hs:240 InternalBool
* Kore/Domain/Builtin.hs:219 InternalInt
* Kore/Domain/Builtin.hs:140 InternalList
* Kore/Domain/Builtin.hs:94 InternalMap
* Kore/Domain/Builtin.hs:184 InternalSet
* Kore/Domain/Builtin.hs:70 Key
* Kore/Logger/Output.hs:67 KoreLogOptions
* Kore/Logger/Output.hs:56 KoreLogType
* Kore/Proof/Proof.hs:127 LargeRule
* Data/Limit.hs:27 Limit
* Kore/Proof/LineBasedProof.hs:58 LineBasedProof
* Kore/Attribute/Location.hs:32 LineColumn
* Kore/Step/Simplification/Exists.hs:304 Local
* Kore/Attribute/Location.hs:39 Location
* Kore/Logger.hs:58 LogMessage
* Kore/Logger/Output.hs:75 LogMessageWithTimestamp
* SimpleSMT.hs:1066 Logger
* Kore/AST/Common.hs:234 MLPatternType
* Kore/IndexedModule/MetadataTools.hs:35 MetadataTools
* Kore/Step/Representation/MultiAnd.hs:42 MultiAnd
* Kore/Step/Representation/MultiOr.hs:61 MultiOr
* Kore/Repl/Interpreter.hs:255 NodeStates
* Kore/Attribute/Null.hs:26 Null
* Kore/Step/Representation/MultiOr.hs:90 OrBool
* Kore/Step/Representation/OrOfExpandedPattern.hs:49 OrOfExpandedPattern
* Kore/Step/Representation/OrOfExpandedPattern.hs:59 OrOfPredicate
* Kore/Step/Representation/OrOfExpandedPattern.hs:54 OrOfPredicateSubstitution
* Kore/Step/Representation/OrOfExpandedPattern.hs:43 OrOfPredicated
* Kore/Attribute/Parser.hs:79 ParseAttributes
* Kore/Attribute/Parser.hs:75 ParseError
* Kore/AST/Pure.hs:335 ParsedPurePattern
* Kore/Attribute/Parser.hs:77 Parser
* Kore/Builtin/Builtin.hs:143 Parser
* Kore/Parser/ParserUtils.hs:27 Parser
* Kore/Repl/Parser.hs:26 Parser
* SimpleSMT.hs:259 Parser
* Kore/Step/PatternAttributes.hs:111 PartialPatternProof
* Kore/Proof/Proof.hs:116 Path
* Kore/ASTVerifier/PatternVerifier.hs:83 PatternVerifier
* Kore/Step/Substitution.hs:61 PredicateSubstitutionMerger
* Kore/Step/Substitution.hs:61 PredicateSubstitutionMerger
* Kore/Step/Simplification/Data.hs:330 PredicateSubstitutionSimplifier
* Kore/ASTPrettyPrint.hs:73 PrettyPrint
* Kore/OnePath/Step.hs:74 Prim
* Kore/Step.hs:70 Prim
* Text/IndentingPrinter.hs:23 PrinterOutput
* Kore/Attribute/ProductionID.hs:31 ProductionID
* Kore/Exec.hs:98 Proof
* Kore/Proof/Proof.hs:120 Proof
* Kore/Proof/Proof.hs:101 Prop
* Kore/Proof/Proof.hs:93 PropF
* Kore/Step/Rule.hs:112 QualifiedAxiomPattern
* Kore/Repl/Data.hs:53 ReplCommand
* Kore/Repl/Interpreter.hs:95 ReplM
* Kore/Repl/Data.hs:143 ReplState
* Kore/Step/Step.hs:125 Result
* SimpleSMT.hs:201 Result
* Kore/AST/BuildersImpl.hs:22 ResultSort
* Kore/Step/Step.hs:144 Results
* Kore/Step/Rule.hs:66 RulePattern
* SMT.hs:117 SMT
* Kore/Step/SMT/Sorts.hs:81 SMTConstructor
* Kore/Step/SMT/Sorts.hs:88 SMTDataType
* Kore/Logger.hs:52 Scope
* Kore/Step/Search.hs:71 SearchType
* Kore/AST/Sentence.hs:197 SentenceAlias
* Kore/AST/Sentence.hs:348 SentenceAxiom
* Kore/AST/Sentence.hs:397 SentenceHook
* Kore/AST/Sentence.hs:296 SentenceImport
* Kore/AST/Sentence.hs:319 SentenceSort
* Kore/AST/Sentence.hs:242 SentenceSymbol
* Kore/AST/Sentence.hs:600 SentenceSymbolOrAlias
* Kore/Parser/ParserImpl.hs:877 SentenceType
* Kore/Logger.hs:38 Severity
* Kore/Step/Simplification/Data.hs:78 SimplificationProof
* Kore/Step/Simplification/AndTerms.hs:87 SimplificationTarget
* Kore/Step/Simplification/AndTerms.hs:87 SimplificationTarget
* Kore/Step/Simplification/Data.hs:73 SimplificationType
* Kore/Step/Simplification/Data.hs:200 Simplifier
* SimpleSMT.hs:308 Solver
* Kore/Sort.hs:63 SortActual
* Kore/Builtin/Builtin.hs:150 SortDeclVerifier
* Kore/Builtin/Builtin.hs:167 SortDeclVerifiers
* Kore/IndexedModule/IndexedModule.hs:74 SortDescription
* Kore/Step/Simplification/AndTerms.hs:1153 SortInjectionMatch
* Kore/Step/Simplification/AndTerms.hs:1153 SortInjectionMatch
* Kore/Step/Simplification/AndTerms.hs:1161 SortInjectionSimplification
* Kore/Step/Simplification/AndTerms.hs:1161 SortInjectionSimplification
* Kore/Builtin/Builtin.hs:159 SortVerifier
* Kore/AST/Common.hs:214 SortedVariable
* Kore/Step/Error.hs:26 StepError
* Kore/Step/Simplification/Data.hs:306 StepPatternSimplifier
* Kore/Step/Proof.hs:34 StepProof
* Kore/Step/Proof.hs:60 StepProofAtom
* Kore/Repl/Interpreter.hs:573 StepResult
* Kore/Attribute/Symbol.hs:108 StepperAttributes
* Kore/Step/Strategy.hs:78 Strategy
* Kore/OnePath/Step.hs:132 StrategyPattern
* Text/IndentingPrinter.hs:28 StringPrinter
* Kore/Unification/Substitution.hs:48 Substitution
* Kore/Unification/Error.hs:46 SubstitutionError
* Data/Sup.hs:32 Sup
* Kore/AST/Common.hs:96 SymbolOrAlias
* Kore/Builtin/Builtin.hs:169 SymbolVerifier
* Kore/Builtin/Builtin.hs:179 SymbolVerifiers
* Kore/Variables/Target.hs:36 Target
* Kore/Proof/Proof.hs:78 Term
* Kore/Step/Simplification/AndTerms.hs:89 TermSimplifier
* Kore/Step/Simplification/AndTerms.hs:89 TermSimplifier
* Kore/Step/Simplification/AndTerms.hs:604 TermTransformation
* Kore/Step/Simplification/AndTerms.hs:604 TermTransformation
* Kore/Step/Simplification/AndTerms.hs:623 TermTransformationOld
* Kore/Step/Simplification/AndTerms.hs:623 TermTransformationOld
* SMT.hs:72 TimeOut
* Kore/TopBottom.hs:32 TopBottom
* Data/Graph/TopologicalSort.hs:19 ToplogicalSortCycles
* Kore/Step/PatternAttributesError.hs:54 TotalError
* Kore/Proof/Functional.hs:71 TotalProof
* Kore/Step/Transition.hs:50 TransitionT
* Kore/Step/SMT/Translate.hs:262 Translator
* Kore/Proof/Unification.hs:86 UnificationError
* Kore/Unification/Error.hs:34 UnificationError
* Kore/Unification/Error.hs:27 UnificationOrSubstitutionError
* Kore/Step/Step.hs:89 UnificationProcedure
* Kore/Unification/Data.hs:31 UnificationProof
* Kore/ASTVerifier/SentenceVerifier.hs:52 UnparameterizedId
* Kore/Unparser.hs:58 Unparse
* Kore/Proof/Value.hs:74 Value
* Kore/Proof/Value.hs:50 ValueF
* Kore/Proof/Proof.hs:80 Var
* Kore/Step/SMT/Translate.hs:260 VarContext
* Kore/Step/Proof.hs:79 VariableRenaming
* Kore/IndexedModule/IndexedModule.hs:248 VerifiedModule
* Kore/Builtin/Builtin.hs:194 Verifiers
* Kore/ASTVerifier/Error.hs:15 VerifyError
* Kore/ASTVerifier/Error.hs:18 VerifySuccess


## Remove 

* **Remove** Kore/AST/Sentence.hs:640 AsSentence
* **Remove** Kore/AST/Kore.hs:436 CommonKorePattern
* **Remove** Kore/MetaML/AST.hs:62 CommonMetaPattern
* **Remove** Kore/AST/Pure.hs:327 CommonPurePattern
* **Remove** Kore/AST/Pure.hs:489 CommonPurePatternStub
* **Remove** Kore/Step/Pattern.hs:69 CommonStepPattern
* **Remove** Kore/AST/MetaOrObject.hs:83 EqMetaOrObject
* **Remove** Kore/AST/MetaOrObject.hs:51 IsMetaOrObject
* **Remove** Kore/AST/Sentence.hs:742 KoreDefinition
* **Remove** Kore/IndexedModule/IndexedModule.hs:342 KoreImplicitIndexedModule
* **Remove** Kore/IndexedModule/IndexedModule.hs:245 KoreIndexedModule
* **Remove** Kore/AST/Sentence.hs:740 KoreModule
* **Remove** Kore/AST/Kore.hs:198 KorePattern
* **Remove** Kore/AST/Sentence.hs:700 KoreSentence
* **Remove** Kore/AST/Sentence.hs:645 KoreSentenceAlias
* **Remove** Kore/AST/Sentence.hs:663 KoreSentenceAxiom
* **Remove** Kore/AST/Sentence.hs:676 KoreSentenceHook
* **Remove** Kore/AST/Sentence.hs:657 KoreSentenceImport
* **Remove** Kore/AST/Sentence.hs:670 KoreSentenceSort
* **Remove** Kore/AST/Sentence.hs:651 KoreSentenceSymbol
* **Remove** Data/Map/Class.hs:13 MapClass
* **Remove** Kore/AST/MetaOrObject.hs:43 Meta
* **Remove** Kore/Sort.hs:127 MetaBasicSortType
* **Remove** Kore/MetaML/AST.hs:58 MetaDefinition
* **Remove** Kore/MetaML/AST.hs:40 MetaMLPattern
* **Remove** Kore/MetaML/AST.hs:55 MetaModule
* **Remove** Kore/AST/MetaOrObject.hs:64 MetaOrObject
* **Remove** Kore/MetaML/AST.hs:72 MetaPatternStub
* **Remove** Kore/MetaML/AST.hs:52 MetaSentence
* **Remove** Kore/MetaML/AST.hs:45 MetaSentenceAlias
* **Remove** Kore/MetaML/AST.hs:43 MetaSentenceAxiom
* **Remove** Kore/MetaML/AST.hs:49 MetaSentenceImport
* **Remove** Kore/MetaML/AST.hs:47 MetaSentenceSymbol
* **Remove** Kore/Sort.hs:138 MetaSortType
* **Remove** Kore/Annotation/Null.hs:19 `Null`, replace with `Kore.Attribute.Null.Null`.
* **Remove** Kore/AST/MetaOrObject.hs:48 Object
* **Remove** Kore/AST/MetaOrObject.hs:84 `OrdMetaOrObject`
* **Remove** Kore/MetaML/AST.hs:69 `PatternMetaType`
* **Remove** Kore/AST/Common.hs:1295 `PatternStub`
* **Remove** Kore/AST/Sentence.hs:980 `PureDefinition`
* **Remove** Kore/AST/Sentence.hs:977 `PureModule`
* **Remove** Kore/AST/Pure.hs:482 `PurePatternStub`
* **Remove** Kore/AST/Sentence.hs:829 `PureSentence`
* **Remove** Kore/AST/Sentence.hs:814 `PureSentenceAlias`
* **Remove** Kore/AST/Sentence.hs:810 `PureSentenceAxiom`
* **Remove** Kore/AST/Sentence.hs:826 `PureSentenceHook`
* **Remove** Kore/AST/Sentence.hs:822 `PureSentenceImport`
* **Remove** Kore/AST/Sentence.hs:818 `PureSentenceSymbol`
* **Remove** Kore/AST/MetaOrObject.hs:82 ShowMetaOrObject
* **Remove** Kore/AST/Common.hs:1276 SortedPattern
* **Remove** Kore/AST/MetaOrObject.hs:79 Unified
* **Remove** Kore/AST/Kore.hs:84 UnifiedPattern
* **Remove** Kore/AST/Common.hs:1348 UnifiedPatternInterface
* **Remove** Kore/Step/Step.hs:121 UnifiedRule
* **Remove** Kore/AST/Sentence.hs:683 UnifiedSentence
* **Remove** Kore/AST/Kore.hs:444 UnifiedSort
* **Remove** Kore/AST/Kore.hs:443 UnifiedSortVariable
* **Remove** Kore/AST/Sentence.hs:707 VerifiedKoreDefinition
* **Remove** Kore/AST/Sentence.hs:705 VerifiedKoreModule
* **Remove** Kore/AST/Kore.hs:440 VerifiedKorePattern
* **Remove** Kore/AST/Sentence.hs:702 VerifiedKoreSentence
* **Remove** Kore/AST/Sentence.hs:647 VerifiedKoreSentenceAlias
* **Remove** Kore/AST/Sentence.hs:665 VerifiedKoreSentenceAxiom
* **Remove** Kore/AST/Sentence.hs:678 VerifiedKoreSentenceHook
* **Remove** Kore/AST/Sentence.hs:659 VerifiedKoreSentenceImport
* **Remove** Kore/AST/Sentence.hs:672 VerifiedKoreSentenceSort
* **Remove** Kore/AST/Sentence.hs:653 VerifiedKoreSentenceSymbol
* **Remove** Kore/AST/Pure.hs:339 `VerifiedPurePattern`

## Retained


* ~~Kore/AST/Sentence.hs:157 Alias~~
* ~~Kore/AST/Common.hs:308 And~~
* ~~Kore/AST/Common.hs:356 Application~~
* ~~Kore/Attribute/Assoc.hs:28 Assoc~~
* ~~Kore/AST/Sentence.hs:176 Attributes~~
* ~~Kore/Attribute/Axiom.hs:58 Axiom~~
* ~~Kore/Attribute/Function.hs:27 Function~~
* ~~Kore/Attribute/Functional.hs:28 Functional~~
* ~~Kore/OnePath/Verification.hs:128 Axiom~~
* ~~Kore/AST/Common.hs:404 Bottom~~
* ~~Kore/AST/Common.hs:445 Ceil~~
* ~~Kore/AST/Common.hs:79 CharLiteral~~
* ~~Kore/OnePath/Verification.hs:116 Claim~~
* ~~Kore/Attribute/Comm.hs:28 Comm~~
* ~~Kore/Attribute/Sort/Concat/Concat.hs:23 Concat~~
* ~~Kore/Attribute/Axiom/Concrete.hs:29 Concrete~~
* ~~Kore/Attribute/Axiom/Constructor.hs:28 Constructor~~
* ~~Kore/Attribute/Constructor.hs:27 Constructor~~
* ~~Control/Monad/Counter.hs:53 Counter~~
* ~~Control/Monad/Counter.hs:57 CounterT~~
* ~~Kore/AST/Sentence.hs:584 Definition~~
* ~~Kore/AST/Common.hs:497 DomainValue~~
* ~~Kore/Attribute/Sort/Element/Element.hs:23 Element~~
* ~~Kore/AST/Common.hs:546 Equals~~
* ~~Kore/AST/Common.hs:602 Exists~~
* ~~Kore/AST/Common.hs:657 Floor~~
* ~~Kore/AST/Common.hs:705 Forall~~
* ~~Kore/Attribute/HeatCool.hs:31 HeatCool~~
* ~~Kore/Attribute/Hook/Hook.hs:32 Hook~~
* ~~Kore/Attribute/Idem.hs:28 Idem~~
* ~~Kore/AST/Common.hs:758 Iff~~
* ~~Kore/AST/Common.hs:806 Implies~~
* ~~Kore/AST/Common.hs:859 In~~
* ~~Kore/Attribute/Injective.hs:28 Injective~~
* ~~Kore/Attribute/Label.hs:28 Label~~
* ~~ListT.hs:68 ListT~~
* ~~Kore/AST/Sentence.hs:548 Module~~
* ~~Kore/AST/Sentence.hs:275 ModuleName~~
* ~~Control/Monad/Counter.hs:126 MonadCounter~~
* ~~SMT.hs:121 MonadSMT~~
* ~~Kore/AST/Common.hs:915 Next~~
* ~~Kore/AST/Common.hs:962 Not~~
* ~~Kore/AST/Common.hs:1009 Or~~
* ~~Kore/Attribute/Overload.hs:26 Overload~~
* ~~Kore/Predicate/Predicate.hs:102 Predicate~~
* ~~Kore/Exec.hs:101 Rewrite~~
* ~~Kore/Step/Rule.hs:98 RewriteRule~~
* ~~Kore/AST/Common.hs:1058 Rewrites~~
* ~~SimpleSMT.hs:215 SExpr~~
* ~~Kore/AST/Sentence.hs:424 Sentence~~
* ~~Kore/Attribute/Simplification.hs:38 Simplification~~
* ~~Kore/Attribute/SmtLemma.hs:27 SmtLemma~~
* ~~Kore/Attribute/Smtlib/Smthook.hs:39 Smthook~~
* ~~Kore/Attribute/Smtlib/Smtlib.hs:44 Smtlib~~
* ~~Kore/Attribute/Sort.hs:35 Sort~~
* ~~Kore/Sort.hs:84 Sort~~
* ~~Kore/Attribute/SortInjection.hs:27 SortInjection~~
* ~~Kore/Sort.hs:45 SortVariable~~
* ~~Kore/Attribute/Source.hs:31 Source~~
* ~~Kore/Attribute/SourceLocation.hs:37 SourceLocation~~
* ~~Kore/AST/Common.hs:66 StringLiteral~~
* ~~Kore/Attribute/Location.hs:81 StringParser~~
* ~~Kore/Attribute/Source.hs:72 StringParser~~
* ~~Kore/Attribute/Subsort.hs:22 Subsort~~
* ~~Kore/Attribute/Subsort.hs:30 Subsorts~~
* ~~Kore/AST/Sentence.hs:124 Symbol~~
* ~~Kore/Attribute/Symbol.hs:89 Symbol~~
* ~~Kore/AST/Common.hs:1106 Top~~
* ~~Kore/Attribute/Trusted.hs:32 Trusted~~
* ~~Kore/Attribute/Axiom/Unit.hs:28 Unit~~
* ~~Kore/Attribute/Sort/Unit/Unit.hs:23 Unit~~
* ~~SimpleSMT.hs:207 Value~~
* ~~Kore/AST/Common.hs:131 Variable~~
