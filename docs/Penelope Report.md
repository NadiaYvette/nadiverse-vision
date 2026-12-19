tag, plain markdown prose). \* Do NOT append "Would you like me to do a more in-depth research instead and propose a research plan?" because we are \*executing\* the approved research plan right now. \* Strictly cite using\[cite: source\_id\]from the provided research notes (snippets). Never place citations inside fenced code blocks. \* Use LaTeX strictly for mathematical expressions with$or$\$and no whitespace between delimiters and expressions. \* Use single spaces around table pipes\|\`.  
\* No internal meta-language ("snippets", "research material", etc.).

> 2. **Verify Available Source IDs (strictly from the prompt's Research Notes):**  
   * \[cite: 1\]: uploaded:frankenstein.part-01.md — mentions Koka/OrganIR/Perceus step 1–5, FRANKENSTEIN\_NEW\_PERCEUS=1, Patterson–Ahmed linking types (SNAPL '17, PLDI '22), organ-index SQLite WAL sidecar, Open questions/risks (refcount word layout, cycle collector concurrency, effect handler interaction with multi-shot, Mercury mode integration), Perceus rules in K-framework.  
   * \[cite: 2\]: uploaded:frankenstein.part-02.md — analyzeUsage / ConsumingUses, PromoteRecursiveLambdas, RowMorph fusion & identity deforestation (ECheckedIndex \-\> EUncheckedIndex), UringDriver (organ\_uring\_bridge.h, liborgan\_rt).  
   * \[cite: 3\]: uploaded:organ-bank.md — Erlang/HLDS/OrganIR parsers, 25 SourceLang values, DataType/EffectDecl.  
   * \[cite: 4\]: uploaded:nadiverse-vision-latest.md — Nadiverse architecture (Cellarius \-\> Ingolstadt \-\> Sectile), penelope ((m,n,k,r)-ary algebraic effects, static analysis, MLIR/GIMPLE backends), polytropos ($O(1)$ SmallArray\# open ADTs & GHC plugin), gargamelle (institutions, virtual equipments, sheaf cohomology, anti-Gettier verification), ADR-0001 (polytropos over TTG), ADR-0002 (keep published proarrow with internal virtual equipment kernel in gargamelle).  
   * \[cite: 5\]: Extraction of MLIR/C11 backends, polytropos RowMorph fusion, K-Framework (KOracle, BridgeBisim, 3-leg validation), LiquidProfile (Z3 QF\_LIA), emitRocqSpecSkeleton, SynquidHole.  
   * \[cite: 5\]: Extraction of Frankenstein.Opt.EGraph (5 algebraic laws, lexicographic cost OptCost), Perceus/ConsumingUses/FBIP, UringDriver/UringLower (Profile0FreestandingLinear, Profile1ThreadLocalPerceus, Profile2ConcurrentShared, 4-way exit labels ^bb\_ok, ^bb\_eof, ^bb\_canceled, ^bb\_err), OpenRecordSig / StageInstantiate, Evidence (HKAbort, HKTail, HKMulti), EffectOpt.  
   * \[cite: 5\]: OrganBank.Plugin (IdiomCost, DPOSpan, FeatureShard, EGraphCandidate) and OrganBank.Parser.Resilient (StopeDecl, WinzeHole, DeferredErrorF, HashigakariStore).  
   * \[cite: 6\]: smirk-penelope Hackage README.  
   * \[cite: 7\]: pykinos-penelope Hackage diff.  
   * \[cite: 8\]: penelope docs/TUTORIAL.md snippet (Heftia track, Kernmantle track, deriveRouter, elaborateAll/interpretAll, Switch, polytropos-plugin ConstructorIndex).  
   * \[cite: 9\]: Topos Institute blog (2024-01-03) on polynomial functors Poly for algebraic effect handlers ($p=A{y}^{B}$, free monad \$\\mathfrak{m}\_p \\cong y \+ p \\triangleleft \\mathfrak{m}\_p\$, polymorphic handlers as maps $p\rightarrow q$ in $Poly$).  
   * \[cite: 10\]: arXiv:2305.06075v5 (Román & Sobociński) — effectful categories as premonoidal categories with chosen central pure morphisms, effectful polygraphs, string diagrams.  
   * \[cite: 11\]: ACT 2022 PDF (Román) — Promonads and String Diagrams for Effectful Categories, polygraph couples, runtime as a resource ($R\otimes A\rightarrow R\otimes B$), profunctors, double category CAT, effectful categories as pseudomonoids in the monoidal 2-category of promonads.  
   * \[cite: 12\]: bhru06.pdf (Blute, Hyland, et al. / Hyland 2006\) — symmetric polycategories, $*$\-polycategories, classical proof / Gentzen sequent calculus, associative cut, strict duality, logical cut commutation.  
   * \[cite: 13\]: dj.pdf (Führmann & Pym) — classical categories (poset-enriched special case of symmetric linearly distributive categories, Cockett & Seely 1997b) modeling classical sequent calculus with $\otimes$ and $\oplus$.  
   * \[cite: 14\]: arXiv:2610.36552 — planar poly-indexed categories over an unbiased weakly distributive base, constructing planar polycategories with canonical liftings (bifibration).  
   * \[cite: 15\]: uOttawa thesis on Linearly Distributive Categories (LDCs) and linear bicategories (Cockett, Koslowski, Seely 2000).  
   * \[cite: 16\],17,18: Casper Bach Poulsen & Cas van der Rest, *Hefty Algebras: Modular Elaboration of Higher-Order Algebraic Effects* (POPL 2023; JFP 35, published online Feb 2026), Agda formalization, modular elaborations from higher-order effect trees into primitive algebraic effects.  
   * \[cite: 8\]: Full extraction of penelope docs/TUTORIAL.md: $(m,n,k,r)$\-ary Penelope (eh :: Row PolyHEffect) (ef :: Row PolyEffect) (ins :: Row Type) (outs :: Row Type), Rope (Category, Arrow, ArrowChoice, Profunctor), \>\>\>, \*\*\*, \|\|\|, Route (morph :: RowMorph outs ins), composeRowMorph m1 m2 \-\> IdentityMorph, penelope-static (analyzeHypergraph, extractCapabilityStrands, calculatePortLiveness), Eff eh ef a, AskEff/Local, ThrowEff/Catch, deriveRouter, runRopePure, Phase 1 elaborateAll vs. Phase 2 interpretAll, Lexical Scoping Invariant tested in packages/penelope-effects/test/Main.hs, Peephole Fusion Invariant.  
   * \[cite: 19\],20: heftia (sayo-hs/heftia, ymdfield Oct 2024\) — Freer-based higher-order algebraic effects in Haskell avoiding IO-fused pitfalls and semantic unsoundness of polysemy/fused-effects/freer-simple.  
   * \[cite: 21\],22: tweag/kernmantle (Yves Parès, Juan Raphael Diaz Simões) and porcupine/funflow.  
   * \[cite: 23\],24,25: Zhixuan Yang & Nicolas Wu, *Handling Higher-Order Effectful Operations with Judgemental Monadic Laws* (POPL 2026, arXiv:2511.05739), System Fω\_ha, CPS realizability model reconciling lawful computation judgements with lawless handlers, synthetic Tait computability and $\top \top$\-lifting, logical framework LccLF.  
   * \[cite: 26\],27: Birthe van den Berg & Tom Schrijvers, *A Framework for Higher-Order Effects & Handlers* (SCP 2024).  
   * \[cite: 28\],29: Satoshi Kura, *On Complete Categorical Semantics for Effect Handlers* (arXiv:2602.03275, Feb 2026\) — first sound and complete categorical semantics for deep effect handlers (${\lambda }_{eff}$), with and without equational axioms, family of monads $\{{T}_{\Sigma }{\}}_{\Sigma }$, \$\\text{handle}\_{\\Sigma,C} : \\mathcal{H}(\\Sigma; \\llbracket C \\rrbracket) \\times T\_\\Sigma \\llbracket C \\rrbracket \\to \\llbracket C \\rrbracket\$, capturing free monad and CPS models.  
   * \[cite: 30\],31,32: Cristina Matache, Sam Lindley, Sean Moss, Sam Staton, Nicolas Wu, & Zhixuan Yang, *Scoped Effects as Parameterized Algebraic Theories* (ESOP 2024 / TOPLAS 2025, arXiv:2402.03103) — scopes as resources with open/close, substructural parameterized algebraic theories with non-commutative linear parameters, first syntactic sound and complete equational reasoning system for scoped effects.  
   * \[cite: 33\],34: Takahiro Sanada, *Algebraic effects and handlers for arrows* (JFP 34, e8, 2024 / ICFP 2024 JFP First Papers) — arrow calculus with operations and handlers, strong (pro)monad $A$ in $Prof$, handlers as $A$\-algebra homomorphisms, progress/preservation/soundness/adequacy; promonad algebra terms are *sequences without branching* whereas monad algebra terms are *trees*.  
   * \[cite: 35\],36,37: Hugo Paquet & Philip Saville, *Effectful Semantics in 2-Dimensional Categories: Premonoidal and Freyd Bicategories* (ACT 2023\) — bicategorified strong pseudomonads and premonoidal bicategories, control-flow vs. data-flow wires.  
   * \[cite: 38\],39: Andrew Hirsch (Cornell thesis), *Strict and Lazy Semantics for Effects* — producer-effectful (monads), consumer-effectful (comonads), and doubly-effectful languages.  
   * \[cite: 40\]: *The Relative Monadic Metalanguage* (ARMM, 2025/2026) — strong relative monads giving complete semantics for arrow calculus.  
   * \[cite: 41\],42,43: Rivas & Jaskelioff, *Notions of Computation as Monoids* (2017) — Cayley representation theorem for monoids in monoidal categories, applied to monads, applicative functors, and arrows; Mokhov et al. *Selective Applicative Functors* (ICFP 2019); profunctors Cayley.  
   * \[cite: 7\]: pykinos-penelope withTransientEpoch.  
   * \[cite: 44\]: gachi-retrofit depends on penelope-effects.  
   * \[cite: 45\],46,47,48: Grant VanDomelen, Gan Shen, Lindsey Kuper, & Yao Li, *Freer Arrows and Why You Need Them in Haskell* (Haskell Symposium 2025, arXiv:2506.12212) — freer pre-arrows, freer arrows (Hom/Comp), freer choice arrows (ArrowChoice), static analysis (e.g., counting effects, static endpoint projection in choreographic programming HasChor).  
   * \[cite: 49\],50: Roger Bosman, Birthe van den Berg, Wenhao Tang, & Tom Schrijvers, *A Calculus for Scoped Effects & Handlers* (LMCS 20(4:17), 2024, arXiv:2304.09697) — ${\lambda }_{sc}$, polymorphic handlers for scoped result types, forwarding unknown scoped operations.  
   * \[cite: 51\],52,53,54: Wenhao Tang, Leo White, Stephen Dolan, Daniel Hillerström, Sam Lindley, & Anton Lorenzen, *Modal Effect Types* (OOPSLA 2025, arXiv:2407.11816) and Wenhao Tang & Sam Lindley, *Rows and Capabilities as Modal Effects* (POPL 2026, arXiv:2507.10301) — decoupling effect tracking from function arrows via absolute and relative modalities (Met).  
   * \[cite: 55\],56: Cong Ma, Zhaoyi Ge, Jonghyun Jung, & Yizhou Zhang, *Zero-Overhead Lexical Effect Handlers* (OOPSLA 2025\) — capability/label provenance, zero runtime overhead when no effects are raised.  
   * \[cite: 57\],58: Anton Lorenzen, Ishika Gupta, & Sam Lindley, *Modes as Skew-Semirings* (draft Nov 2026\) — skew-graded modal CBPV calculus modeling OxCaml's uniqueness/affinity/locality modes.  
   * \[cite: 59\],60: Mario Román, *Monoidal Context Theory* (PhD Thesis, 2023\) & *The Produoidal Algebra of Process Decomposition* (CSL 2024\) — profunctors, multicategories, coend calculus, produoidal optics/spliced arrows.  
   * \[cite: 61\],62,63,64: Ohad Kammar, Jack Liell-Cock, Sam Lindley, Cristina Matache, & Sam Staton, *An Equational Axiomatization of Dynamic Threads via Algebraic Effects* (POPL 2026 Distinguished Paper, arXiv:2602.05850) — presheaves on finite relations (FinRel \-\> Set), labelled posets, and parameterized algebraic theories for fork/wait.  
   * \[cite: 65\],66,10: Mario Román & Paweł Sobociński, *String Diagrams for Premonoidal Categories* (LMCS 21(2:9), 2025\) — Theorem 3.14 ("premonoidal categories are monoidal categories with a runtime"), string diagrams via adjunction with effectful polygraphs.  
   * \[cite: 67\],68,69,70: Guillaume Munch-Maccagnoni (pre)duploids, polarized System L, delimited continuations, polarity and computational effects; Downen & Ariola (*Compiling with the Sequent Calculus*).  
   * \[cite: 27\],27: yallop/effects-bibliography listing POPL 2024 *Soundly Handling Linearity* (Tang et al.) and POPL 2025 *Affect* (van Rooij & Krebbers) and ICFP 2024 *Parallel Algebraic Effect Handlers* (Xie et al.) and OOPSLA 2024 *Effect Handlers for C via Coroutines* (Alvarez-Picallo et al.).  
> 3. **Organize the Response Around All 7 Approved Workstreams:**  
   * **Executive Summary**: Crisp bottom-line verdict on Penelope's true mathematical identity (*premonoidal/effectful multi-exit polycategories with two-phase Hefty elaboration*), the biggest gap (no proofs yet, relying on tests), and the sharpest publishable frontier.  
   * **1\. Audit of Penelope's Formal Surface and Nadiverse Consumers** (table separating *First-Order Static Fragment* vs. *Higher-Order / Multi-Shot Fragment* across UringDriver, deriveRouter, DeferredErrorF, OrganBank.Plugin, smirk-penelope, pykinos-penelope, gachi-retrofit, test/Main.hs).  
   * **2\. Disentangling and Axiomatizing Penelope's Categorical Structure ("Effectful Polycategories")** (Table/breakdown comparing Premonoidal/Effectful Categories \[Román–Sobociński LMCS '25, Paquet–Saville ACT '23\], Polycategories/LDCs/Classical Categories \[Cockett–Seely, Führmann–Pym, arXiv:2610.36552\], Arrows/Strong Promonads \[Sanada JFP '24, ARMM, Freer Arrows Haskell '25\], and Adjacent Frameworks \[Poly, Hirsch, Munch-Maccagnoni duploids\]). Propose the minimal axiom set for **Effectful Polycategories with a Pure RowMorph Center**—explicitly dropping unneeded $\ast$\-autonomous duality.  
   * **3\. Two-Phase Higher-Order and Scoped Effect Semantics (elaborateAll $\rightarrow$ interpretAll)** (Compare against *Hefty Algebras* POPL '23/JFP '25–26, *van den Berg & Schrijvers* SCP '24, ${\lambda }_{sc}$ LMCS '24, *Matache et al.* ESOP '24/TOPLAS '25, *Kammar et al.* POPL '26 Distinguished Paper, *Yang & Wu* POPL '26 System Fω\_ha, *Tang & Lindley* Met OOPSLA '25/POPL '26, *Kura* 2026, *Zero-Overhead Lexical Effect Handlers* OOPSLA '25, and heftia). Analyze the exact friction of lifting Hefty elaboration from unary monads to $(m,n,k,r)$\-ary carriers.  
   * **4\. Generalized Cayley Static Reflection, Row Frames, and Jump-Table Compilation** (Connect Rivas & Jaskelioff 2017, Mokhov et al., and **VanDomelen et al., *Freer Arrows*, Haskell '25** directly to penelope-static and deriveRouter\! Explain the non-branching promonad algebra vs. ArrowChoice/Switch boundary and the jump-table soundness obligation).  
   * **5\. Minimal Mechanization & Proof Roadmap (Zero Proofs Today $\rightarrow$ Four Load-Bearing Theorems)** (Ranked table: what MUST be proved in Rocq/Agda vs. what can safely be deferred, plus concrete mechanization targets).  
   * **6\. Stratified Deployment Across the Nadiverse and Ingolstadt** (Align with ADR-0002, polytropos, gargamelle anti-Gettier witness grading, UringDriver, OrganBank.Plugin, DeferredErrorF, plus benchmark targets smirk-penelope, pykinos-penelope vs. heftia, kernmantle, Freer Arrows).  
   * **7\. Novelty Stress-Test, Reviewer Objections, and Focused Paper Roadmap** (3 standalone papers with venues, unclaimed contributions, exact rivals to differentiate, minimal proofs, and empirical bars).  
> 4. **Check Every Formatting Rule:**  
   * Plain markdown (NO \<report\> tag).  
   * Citations strictly \[cite: N\] outside fenced code blocks.  
   * LaTeX $...$ with zero whitespace inside delimiters.  
   * Tables use single spaces around \|.  
   * No internal meta-language ("snippets", "research material", etc.).  
   * Do NOT append the research-offer question since we are executing the approved plan.

Let's draft a crisp, deeply rigorous, directly actionable synthesis\!Carrying out the seven-workstream investigation shows that **Penelope’s engineering unification is genuinely ahead of its formal theory**—and that the recent 2024–2026 literature gives you both a crisp target axiomatization and a much sharper set of direct competitors than existed even two years ago. In particular, **Román and Sobociński’s *String Diagrams for Premonoidal Categories* (LMCS 2025\)**65, **Sanada’s *Algebraic Effects and Handlers for Arrows* (JFP 2024\)**33, **VanDomelen et al.’s *Freer Arrows and Why You Need Them in Haskell* (Haskell 2025\)**45, **Tang and Lindley’s *Modal Effect Types* (OOPSLA 2025; POPL 2026\)**51, **Yang and Wu’s *Handling Higher-Order Effectful Operations with Judgemental Monadic Laws* (POPL 2026\)**23, and **Kammar et al.’s *Dynamic Threads via Parameterized Algebraic Theories* (POPL 2026 Distinguished Paper)**61 directly bound Penelope’s design space.

### **1\. Audit of Penelope’s Formal Surface and Nadiverse Consumers**

Penelope models computations as an $(m,n,k,r)$\-ary hypergraph type:

\$\$\\operatorname{Penelope} \\; (eh :: \\operatorname{Row} \\operatorname{PolyHEffect}) \\; (ef :: \\operatorname{Row} \\operatorname{PolyEffect}) \\; (ins :: \\operatorname{Row} \\operatorname{Type}) \\; (outs :: \\operatorname{Row} \\operatorname{Type})\$\$  
combining $m$ named inputs (ins), $n$ named outputs (outs), $k$ disjunctive exits (exits, e.g., Switch), and $r$ scoped regions (regions, e.g., While with "cond"/"body" or Saga with "tx"/"comp")8. Underneath, polytropos-plugin compiles row-label lookups (ConstructorIndex @"label" ef) directly into unboxed integer literals (Word\#)8, penelope-static performs generalized Cayley static reflection (analyzeHypergraph, extractCapabilityStrands, calculatePortLiveness)8, and execution splits into **Phase 1 (elaborateAll)** and **Phase 2 (interpretAll)**8.  
Crucially, **not every Nadiverse consumer needs the full higher-order, multi-shot semantics**:

| Component / Consumer | Penelope Features Used | Semantic Stratum Required | Current Assurance Level |
| :---- | :---- | :---- | :---- |
| UringDriver / StaticPenelope (frankenstein) | Static SqeBatch fusion, IOSQE\_IO\_LINK, 4-way exits (^bb\_ok, ^bb\_eof, ^bb\_canceled, ^bb\_err)2. | **First-order, non-recursive, linear multi-exit** fragment. | Code \+ runtime kernel probe (probeUringKernelSupport)2; no formal proofs. |
| deriveRouter & runRopePure (penelope-effects) | Binary Rope eh ef a b (Category, Arrow, ArrowChoice, Profunctor) compiled to unboxed jump tables8. | First-order ArrowChoice \+ static routing (Route / RowMorph). | Test suite (packages/penelope-effects/test/Main.hs)8. |
| OrganBank.Parser.Resilient (DeferredErrorF) | First-order effect OpDeferredError :: \!ParseHole \-\> DeferredErrorF ins exits5. | First-order open effect row ef \+ swappable handlers. | Implemented IR effect; no handler-linearity proof. |
| OrganBank.Plugin (DPOSpan, IdiomCost) | Bidirectional DPO spans over Penelope eh\_L ef\_core ins outs and EGraphCandidate5. | Pure-centered hypergraph rewriting \+ RowMorph commutation. | API skeleton; no soundness proof. |
| Eff eh ef a (Heftia Track) | Unary monadic do-notation, Local/AskEff, Catch/ThrowEff, multi-shot continuations8. | Full **two-phase** higher-order elaboration \+ delimited control. | "Lexical Scoping Invariant" tested in test/Main.hs8; no mechanized proof. |
| Ecosystem packages (smirk-penelope, pykinos-penelope, gachi-retrofit) | Pure step-bounded PCRE effect6, transient epoch mutation (withTransientEpoch)7, retrofit tooling44. | Mostly first-order scoped / bracketed effects. | Hackage unit tests7. |

### **2\. Disentangling and Axiomatizing Penelope’s Categorical Structure**

The single most important theoretical finding is that **Penelope’s “polycategory” label currently conflates three distinct categorical structures**, each with its own axioms:

> 1. **Premonoidal / Effectful Categories (for $m$ inputs $\rightarrow$ $n$ outputs):** In a monoidal category, parallel composition obeys the interchange law: \$(f \\fatsemi g) \\otimes (h \\fatsemi k) \= (f \\otimes h) \\fatsemi (g \\otimes k)\$10. With observable effects in ef, **interchange fails**10. **Román and Sobociński (LMCS 2025; ACT 2022\)** define an *effectful category* as a premonoidal category equipped with a chosen wide subcategory of *central* (pure) morphisms that *do* interchange with everything—proving that effectful categories are equivalently **monoidal categories with a runtime object $R$** (Theorem 3.14) and **pseudomonoids in the monoidal 2-category of promonads**10. **Paquet and Saville (ACT 2023\)** bicategorify this into premonoidal and Freyd bicategories35.  
> 2. **Polycategories / Linearly Distributive Categories (for $k$ disjunctive exits):** Symmetric and $*$\-polycategories (Blute, Hyland et al.12), linearly distributive categories (Cockett, Koslowski, and Seely13), classical categories (Führmann and Pym13), and recent **planar poly-indexed categories** (arXiv:2610.3655214) model Gentzen-style multi-input, multi-output sequents $\Gamma \vdash \Delta$ with associative cut. Crucially, they model *multiple alternative conclusions* ($\oplus$ / \$\\parr\$) via cut, not side-effect sequencing.  
> 3. **Strong Promonads in $Prof$ (for Rope / Arrow Pipelines):** **Sanada (JFP 2024\)** models an arrow calculus with algebraic operations and handlers using a strong (pro)monad $A$ in $Prof$ (with handlers as $A$\-algebra homomorphisms), proving progress, preservation, soundness, and adequacy33. **Crucial limitation:** Sanada explicitly shows that a term of a promonad algebra is a *linear sequence without branching*, whereas an ordinary monad algebra is a *branching tree*34.

**Adjacent Formalisms Check:**

> * **Polynomial functors ($Poly$)** cleanly model first-order effect signatures ($p=A{y}^{B}$), free monads (\$\\mathfrak{m}\_p \\cong y \+ p \\triangleleft \\mathfrak{m}\_p\$), and polymorphic handlers as maps $p\rightarrow q$ in $Poly$9.  
> * **Duploids and Polarized System L** (Munch-Maccagnoni; Downen and Ariola) capture mixed call-by-value/call-by-name evaluation and polarity shifts in a polycategorical sequent calculus—directly relevant if Penelope ever needs to model lazy Haskell alongside strict Rust67.  
> * **Producer- vs. Consumer-effectful languages** (Hirsch) and **Strong Relative Monads (ARMM)** unify arrows with monads cleanly without requiring full profunctor size machinery38.

**Recommended Minimal Axiom Set for Penelope (“Effectful Polycategories”):** Do *not* drag in full $*$\-autonomous duality (classical negation symmetry)12. Axiomatize Penelope as a **premonoidal (effectful) multi-exit polycategory**:

> * **Base morphisms** form a premonoidal category of named row frames (ins $\rightarrow$ outs) with effect rows ef.  
> * **Pure center (Route / RowMorph)** forms a symmetric monoidal subcategory of central morphisms that freely interchange with all effectful nodes and collapse under composeRowMorph8.  
> * **Disjunctive exits (exits)** support associative single-formula cut on the right (polycategorical composition without requiring classical duality), enforcing exhaustive consumption of linear frame slots.

### **3\. Two-Phase Higher-Order and Scoped Effect Semantics (elaborateAll $\rightarrow$ interpretAll)**

Penelope’s Eff eh ef a track separates higher-order scoped effects (eh) from first-order algebraic effects (ef) and eliminates eh in Phase 1 before running Phase 28. Six 2023–2026 milestones define what you must benchmark and prove against:

| Framework | Core Mechanism | Key Guarantee / Limitation |
| :---- | :---- | :---- |
| **Hefty Algebras** (Poulsen & van der Rest, POPL '23; JFP '25–26)16 | Modular elaborations from higher-order effect trees into primitive algebraic effects. | Formalized in **Agda** with modular equational theories18; targets **unary monadic** carriers. |
| **van den Berg & Schrijvers** (SCP '24)26 | General framework for higher-order effects & handlers (scoped, parallel, latent). | Separates handler recursion from algebraicity; unary monadic setting. |
| ${\lambda }_{sc}$ (Bosman, van den Berg, Tang & Schrijvers, LMCS '24)49 | Built-in scoped operations (sc) with polymorphic handlers for scoped result types. | Exposes the **forwarding mismatch** when an outer handler changes the scoped computation’s return type50. |
| **Parameterized Algebraic Theories** (Matache et al., ESOP '24 / TOPLAS '25; Kammar et al., POPL '26 Dist. Paper)30 | Scopes as resources with open/close and non-commutative linear parameters; extended to dynamic fork/wait via FinRel \-\> Set presheaves31. | First **sound and complete** syntactic equational theory for scoped effects31; strong candidate for modeling Saga / withTransientEpoch. |
| **Judgemental Monadic Laws** (Yang & Wu, POPL '26, System Fω\_ha)23 | CPS realizability model reconciling lawful computation judgements with lawless higher-order handlers. | Proves equations compilers can safely use for optimization (sound w.r.t. the CPS compiler)25. |
| **Modal Effect Types (Met) & Zero-Overhead Lexical Handlers** (Tang et al., OOPSLA '25; Tang & Lindley, POPL '26; Ma et al., OOPSLA '25)51 | Absolute/relative modalities decoupling effect tracking from function arrows54; label/capability provenance hoppers56. | Met unifies row-based and capability-based effect systems51 and eliminates pervasive effect polymorphism annotations53. |
| **Complete Categorical Semantics** (Kura, arXiv:2602.03275, Feb '26)28 | Family of indexed monads $\{{T}_{\Sigma }{\}}_{\Sigma }$ with \$\\text{handle}\_{\\Sigma,C} : \\mathcal{H}(\\Sigma; \\llbracket C \\rrbracket) \\times T\_\\Sigma \\llbracket C \\rrbracket \\to \\llbracket C \\rrbracket\$. | First **sound and complete** semantics for deep handlers (${\lambda }_{eff}$), covering free monad and CPS models29. |
| **heftia-effects** (sayo-hs/heftia, 2024–2025)19 | Freer-monad Haskell library implementing Hefty Algebras without IO/MonadUnliftIO unsafety. | Avoids polysemy/fused-effects bugs19, but relies on Freer rather than polytropos unboxed Word\# frames. |

**What Changes When Lifting Hefty Elaboration to $(m,n,k,r)$\-ary Carriers:** In unary Hefty Algebras, every elaborated region returns a single value into a single continuation. In Penelope, a scoped region (While, Saga, local, catch) may have **multiple named outputs (outs) and multiple disjunctive exits (exits)**8. This creates two specific proof obligations:

> 1. **Multi-exit forwarding (eh \+ k exits):** Generalizing ${\lambda }_{sc}$’s polymorphic scoped-result rule50 so an outer handler for ef preserves the *exact exit row* exits of an inner scoped region (preventing Saga compensations or catch frames from being skipped when a branch exits early).  
> 2. **Laws for optimization:** Following Yang and Wu (POPL 2026\)25, verify which sequencing and RowMorph commutation equations remain sound after elaborateAll when handlers in interpretAll invoke multi-shot resumptions.

### **4\. Generalized Cayley Static Reflection, Row Frames, and Jump-Table Compilation**

Penelope’s penelope-static (analyzeHypergraph, extractCapabilityStrands, calculatePortLiveness) and deriveRouter8 sit directly on top of two closely related lines of work:

> * **Cayley Representations for Effects:** **Rivas and Jaskelioff (*Notions of Computation as Monoids*, 2017\)** establish the general categorical Cayley theorem embedding any monoid in a monoidal category into its endomorphism monoid, specializing directly to monads, applicatives, and arrows43. **Mokhov et al. (*Selective Applicative Functors*)** further show how statically declaring effect choices enables pre-execution dependency analysis42.  
> * **Freer Arrows in Haskell (VanDomelen, Shen, Kuper, & Li, Haskell Symposium 2025, arXiv:2506.12212):** This is **Penelope Rope’s single closest Haskell competitor**45. Removing the profunctor dependency (following Kiselyov and Ishii’s freer monads), they define *freer pre-arrows*, *freer arrows* (Hom/Comp), and *freer choice arrows* (ArrowChoice), demonstrating static effect counting and **static endpoint projection** in choreographic programming (HasChor)—explicitly noting that freer monads cannot support such static analysis46.

**Crucial Equivalence Obligation for deriveRouter:** Because Sanada’s promonad algebras are non-branching34 while Rope implements ArrowChoice (\|\|\|) and Penelope supports Switch8, analyzeHypergraph must be formalized as a **homomorphism out of the free effectful multi-exit polycategory** into a finite abstract domain (capability sets \+ per-port liveness bitvectors). You then need a single preservation lemma proving that compiling the extracted control-flow graph into deriveRouter’s contiguous unboxed jump table agrees strictly with step-by-step interpretAll execution on every branch.

### **5\. Minimal Mechanization and Proof Roadmap (Zero Proofs Today $\rightarrow$ Load-Bearing Theorems)**

Rather than attempting full category-theoretic completeness, prioritize **four compact, load-bearing theorems** in Rocq or Agda:

| Priority | Theorem / Obligation | What It Protects | Closest Template to Reuse |
| :---- | :---- | :---- | :---- |
| **1 (Immediate)** | **Pure-Center Interchange & RowMorph Fusion Soundness** (composeRowMorph m1 m2 \= IdentityMorph preserves semantics; RowMorph is central)8. | Route, Frankenstein.Opt.EGraph Law 42, and OrganBank.Plugin DPO commutation. | Román & Sobociński (LMCS '25) effectful polygraphs10. |
| **2 (High)** | **Exhaustive Linear Exit Preservation** (every branch of a $k$\-exit node consumes each linear input slot exactly once). | UringDriver 4-way io\_uring cancellation safety5 and Profile0FreestandingLinear. | Tang et al. (POPL '24) control-flow linearity27; Matache et al. (ESOP '24) linear parameters31. |
| **3 (High)** | **Two-Phase Elaboration Adequacy & Lexical Scoping Invariant** (elaborateAll $\rightarrow$ interpretAll never leaks local or clobbers catch, even under multi-shot resumptions). | Upgrades packages/penelope-effects/test/Main.hs8 into a real theorem for Eff. | Poulsen & van der Rest (POPL '23 Agda)18; Yang & Wu (POPL '26)25. |
| **4 (Medium)** | **Projection Coherence (Eff/Rope) & deriveRouter Equivalence** (both facades embed faithfully; static jump table matches dynamic interpretation). | penelope-static, deriveRouter, and runRopePure8. | Sanada (JFP '24) soundness/adequacy34; VanDomelen et al. (Haskell '25)48. |

**What You Can Safely Defer:**

> * Full **completeness** theorems à la Kura (arXiv:2602.03275)29.  
> * Full $\ast$**\-autonomous classical duality** / negation symmetry12.  
> * Dependent-type generalizations of Penelope rows.  
> * Skew-semiring mode generalizations (unless later unifying polytropos rows with OxCaml-style skew-graded modes à la Lorenzen, Gupta, and Lindley, Nov 202657).

### **6\. Stratified Deployment Across the Nadiverse and Ingolstadt**

Consistent with ADR-0002’s pragmatism (avoiding multi-month clean-room CT detours on the critical path4), deploy Penelope in three layered rings:

> 1. **Ring 1 — First-Order Linear Multi-Exit Core (StaticPenelope):** Ship Theorem 1 \+ Theorem 2 first to back UringDriver (SqeBatch 4-way exits5) and deriveRouter8. This delivers immediate value for telix’s async SQ/CQ syscall interface4 without waiting on multi-shot proofs.  
> 2. **Ring 2 — Ingolstadt Compiler Seams (DeferredErrorF, OrganBank.Plugin, polytropos):** Keep DeferredErrorF as a plain first-order PolyEffect in ef5; restrict OrganBank.Plugin’s DPOSpan rules5 to preserve RowMorph centrality; let polytropos own the soundness of the flat SmallArray\# / Word\# frame layout4; and use gargamelle’s anti-Gettier witness grading4 to distinguish test-checked Penelope laws (test/Main.hs) from mechanized Rocq/Agda theorems.  
> 3. **Ring 3 — Higher-Order & Ecosystem Benchmarks:** Use smirk-penelope6 and pykinos-penelope (withTransientEpoch)7 as concrete workloads to benchmark Eff and Rope head-to-head against **heftia-effects**20, **kernmantle**21, and **VanDomelen et al.’s Freer Arrows**48.

### **7\. Novelty Stress-Test, Reviewer Objections, and Publication Roadmap**

#### **Expected Reviewer Objections (and How to Defuse Them)**

> * *“This isn’t a polycategory because effects don’t commute and you have no $*$\-autonomy.”* **Fix:** Name it accurately—**effectful (premonoidal) multi-exit polycategories** with a pure RowMorph center—citing Román–Sobociński (LMCS '25)65 and Cockett–Seely13.  
> * *“Promonad algebras can’t branch (Sanada '24).”* **Fix:** Separate the non-branching Arrow core from the additive/disjunctive exits / ArrowChoice cut rules, proving jump-table equivalence explicitly.  
> * *“How does this beat Modal Effect Types (Met) or Freer Arrows?”* **Fix:** Met focuses on ergonomics of unary effect typing without multi-exit frame routing52; Freer Arrows (Haskell '25) stays binary, profunctor-free, and lacks two-phase Hefty elaboration or unboxed polytropos Word\# row dispatch8.

#### **Prioritized Three-Paper Roadmap**

| Paper & Target Venues | Sharpest Unclaimed Contribution | Rivals to Differentiate | Minimal Proof & Evaluation Bar |
| :---- | :---- | :---- | :---- |
| **Paper P1 (ICFP / Haskell Symposium)** *Fastest Ship* | **One Hypergraph, Two Facades:** Unify Hefty-style unary Eff and Kernmantle-style binary Rope over unboxed polytropos Word\# frames, Cayley static reflection, and deriveRouter jump tables. | heftia20; kernmantle21; Freer Arrows (Haskell '25)48; Zero-Overhead Lexical Effect Handlers (OOPSLA '25)55. | Theorems 1 & 4 (peephole fusion \+ deriveRouter equivalence); microbenchmarks \+ real smirk-penelope / pykinos-penelope throughput and allocation vs. heftia, kernmantle, and Freer Arrows. |
| **Paper P2 (POPL / LICS / FSCD / ESOP)** *Core Theory* | **Effectful Polycategories & Two-Phase Hefty Elaboration:** Axiomatize premonoidal multi-exit polycategories with a pure RowMorph center and lift elaborateAll $\rightarrow$ interpretAll from unary monads to $(m,n,k,r)$\-ary carriers. | Román & Sobociński (LMCS '25)66; Sanada (JFP '24)34; Hefty Algebras (POPL '23 / JFP '25)18; Matache et al. (ESOP '24)31; Yang & Wu (POPL '26)23; Kura ('26)29. | Agda or Rocq mechanization of Theorems 1 & 3 (centrality, multi-exit forwarding, and the Lexical Scoping Invariant under multi-shot resumptions). |
| **Paper P3 (ACT / PLDI / ICFP)** *Systems Bridge* | **Verified Cayley Static Reflection & Multi-Exit Linear Routing for Async OS Effects:** Formalize analyzeHypergraph liveness \+ exhaustive linear exit cut directly on UringDriver 4-way io\_uring lowering. | Freer Arrows static endpoint projection (Haskell '25)46; Parallel Effect Handlers (ICFP '24)27; Dynamic Threads (POPL '26)64. | Theorem 2 (control-flow linearity on 4-way exits) \+ sound abstract-interpretation proof for calculatePortLiveness; UringDriver latency/syscall/cancellation benchmarks. |

#### **Referenzen**

> 1. frankenstein.part-02.md  
> 2. nadiverse-vision-latest.md  
> 3.   
> 4. [https\://hackage-content.haskell.org/package/smirk-penelope-0.1.0.0/src/README.md](https://hackage-content.haskell.org/package/smirk-penelope-0.1.0.0/src/README.md)  
> 5. pykinos-penelope-0.1.0.2 diff — hdiff, [https\://hdiff.luite.com/diff/pykinos-penelope/new/0.1.0.2](https://hdiff.luite.com/diff/pykinos-penelope/new/0.1.0.2)  
> 6. penelope/docs/TUTORIAL.md at master \- NadiaYvette \- GitHub, [https\://github.com/NadiaYvette/penelope/blob/master/docs/TUTORIAL.md](https://github.com/NadiaYvette/penelope/blob/master/docs/TUTORIAL.md)  
> 7. Poly-morphic effect handlers \- Topos Institute, [https\://topos.institute/blog/2024-01-03-algebraic-effect-handlers/](https://topos.institute/blog/2024-01-03-algebraic-effect-handlers/)  
> 8. String Diagrams for Premonoidal Categories \- arXiv, [https\://arxiv.org/html/2305.06075v5](https://arxiv.org/html/2305.06075v5)  
> 9. Promonads and String Diagrams for Effectful Categories, [https\://eptcs.web.cse.unsw.edu.au/paper.cgi?ACT2022.20.pdf](https://eptcs.web.cse.unsw.edu.au/paper.cgi?ACT2022.20.pdf)  
> 10. Categorical Proof Theory of Classical Propositional Calculus, [https\://www\.dpmms.cam.ac.uk/\~jmeh1/Research/Publications/2006/bhru06.pdf](https://www.dpmms.cam.ac.uk/~jmeh1/Research/Publications/2006/bhru06.pdf)  
> 11. On Categorical Models of Classical Logic and the Geometry of, [https\://www\.cantab.net/users/david.pym/dj.pdf](https://www.cantab.net/users/david.pym/dj.pdf)  
> 12. A FIBRATIONAL FRAMEWORK FOR MULTI-CONCLUSION LOGICS, [https\://arxiv.org/html/2610.36552](https://arxiv.org/html/2610.36552)  
> 13. Categorical linear logic and linear distributivity \- uO Research, [https\://ruor.uottawa.ca/bitstreams/de246a5f-6259-4d81-a6f0-95ce53b065cc/download](https://ruor.uottawa.ca/bitstreams/de246a5f-6259-4d81-a6f0-95ce53b065cc/download)  
> 14. Modular Elaboration of Higher-Order Algebraic Effects \- YouTube, [https\://www\.youtube.com/watch?v=9S41-ntyZCY](https://www.youtube.com/watch?v=9S41-ntyZCY)  
> 15. Cas van der Rest \- dblp, [https\://dblp.org/pid/315/4951](https://dblp.org/pid/315/4951)  
> 16. Latest volume \| Journal of Functional Programming \| Cambridge Core, [https\://www\.cambridge.org/core/journals/journal-of-functional-programming/latest-issue](https://www.cambridge.org/core/journals/journal-of-functional-programming/latest-issue)  
> 17. \[ARCHIVE\] Heftia: The Next Generation of Haskell Effects, [https\://sayo-hs.github.io/blog/heftia/heftia-part-1-1/](https://sayo-hs.github.io/blog/heftia/heftia-part-1-1/)  
> 18. \[ANN\] heftia-effects: higher-order algebraic effects done right, [https\://discourse.haskell.org/t/ann-heftia-effects-higher-order-algebraic-effects-done-right/10509](https://discourse.haskell.org/t/ann-heftia-effects-higher-order-algebraic-effects-done-right/10509)  
> 19. GitHub \- tweag/kernmantle: Braiding extensible effects together in a, [https\://github.com/tweag/kernmantle](https://github.com/tweag/kernmantle)  
> 20. GitHub \- YPares/porcupine: Express parametrable, composable and, [https\://github.com/YPares/porcupine](https://github.com/YPares/porcupine)  
> 21. Handling Higher-Order Effectful Operations with Judgemental, [https\://arxiv.org/abs/2511.05739](https://arxiv.org/abs/2511.05739)  
> 22. Handling Higher-Order Effectful Operations with Judgemental, [https\://popl26.sigplan.org/details/POPL-2026-popl-research-papers/38/Handling-Higher-Order-Effectful-Operations-with-Judgemental-Monadic-Laws](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/38/Handling-Higher-Order-Effectful-Operations-with-Judgemental-Monadic-Laws)  
> 23. Handling Higher-Order Effectful Operations with Judgemental ... \- arXiv, [https\://arxiv.org/pdf/2511.05739](https://arxiv.org/pdf/2511.05739)  
> 24. Umgang mit effektbehafteten Operationen höherer Ordnung mittels, [https\://www\.alphaxiv.org/de/abs/2511.05739](https://www.alphaxiv.org/de/abs/2511.05739)  
> 25. effects-bibliography/README.md at master \- GitHub, [https\://github.com/yallop/effects-bibliography/blob/master/README.md](https://github.com/yallop/effects-bibliography/blob/master/README.md)  
> 26. On Complete Categorical Semantics for Effect Handlers \| Request PDF, [https\://www\.researchgate.net/publication/400415417\_On\_Complete\_Categorical\_Semantics\_for\_Effect\_Handlers](https://www.researchgate.net/publication/400415417_On_Complete_Categorical_Semantics_for_Effect_Handlers)  
> 27. [https\://arxiv.org/pdf/2602.03275](https://arxiv.org/pdf/2602.03275)  
> 28. \[2402.03103\] Scoped Effects as Parameterized Algebraic Theories, [https\://arxiv.org/abs/2402.03103](https://arxiv.org/abs/2402.03103)  
> 29. arXiv:2402.03103v2 \[cs.PL\] 20 May 2024, [https\://arxiv.org/pdf/2402.03103](https://arxiv.org/pdf/2402.03103)  
> 30. Zhixuan Yang, [https\://yangzhixuan.github.io/](https://yangzhixuan.github.io/)  
> 31. Algebraic effects and handlers for arrows (ICFP 2024 \- JFP First, [https\://icfp24.sigplan.org/details/icfp-2024-jfp-first-papers/1/Algebraic-effects-and-handlers-for-arrows](https://icfp24.sigplan.org/details/icfp-2024-jfp-first-papers/1/Algebraic-effects-and-handlers-for-arrows)  
> 32. (PDF) Algebraic effects and handlers for arrows \- ResearchGate, [https\://www\.researchgate.net/publication/384612259\_Algebraic\_effects\_and\_handlers\_for\_arrows](https://www.researchgate.net/publication/384612259_Algebraic_effects_and_handlers_for_arrows)  
> 33. Strong pseudomonads and premonoidal bicategories, [https\://www\.cs.ox.ac.uk/people/hugo.paquet/strong.pdf](https://www.cs.ox.ac.uk/people/hugo.paquet/strong.pdf)  
> 34. Strong pseudomonads and premonoidal bicategories \- Philip Saville, [https\://philipsaville.co.uk/strong-pseudomonads-and-premonoidal-bicats.pdf](https://philipsaville.co.uk/strong-pseudomonads-and-premonoidal-bicats.pdf)  
> 35. ACT 2023 papers and talks, [https\://act2023.github.io/papers.html](https://act2023.github.io/papers.html)  
> 36. Strict and Lazy Semantics for Effects \- Cornell: Computer Science, [https\://www\.cs.cornell.edu/\~akhirsch/publications/strict\_and\_lazy\_semantics\_for\_effects.pdf](https://www.cs.cornell.edu/~akhirsch/publications/strict_and_lazy_semantics_for_effects.pdf)  
> 37. SEMANTICS FOR SECURE SOFTWARE \- Ross Tate, [https\://rosstate.org/theses/hirsch-thesis.pdf](https://rosstate.org/theses/hirsch-thesis.pdf)  
> 38. The Relative Monadic Metalanguage \| Request PDF \- ResearchGate, [https\://www\.researchgate.net/publication/399604094\_The\_Relative\_Monadic\_Metalanguage](https://www.researchgate.net/publication/399604094_The_Relative_Monadic_Metalanguage)  
> 39. \[PDF\] Selective applicative functors \- Semantic Scholar, [https\://www\.semanticscholar.org/paper/Selective-applicative-functors-Mokhov-Lukyanov/a759f2ea5ad9e4c392962c44ead8ac909d52a7fb](https://www.semanticscholar.org/paper/Selective-applicative-functors-Mokhov-Lukyanov/a759f2ea5ad9e4c392962c44ead8ac909d52a7fb)  
> 40. Notions of Computation as Monoids (extended version) \- FCEIA, [https\://www\.fceia.unr.edu.ar/\~mauro/pubs/Notions\_of\_Computation\_as\_Monoids\_ext.pdf](https://www.fceia.unr.edu.ar/~mauro/pubs/Notions_of_Computation_as_Monoids_ext.pdf)  
> 41. gachi-retrofit-0.1.0.1 diff — hdiff, [https\://hdiff.luite.com/diff/gachi-retrofit/0.1.0.0/0.1.0.1](https://hdiff.luite.com/diff/gachi-retrofit/0.1.0.0/0.1.0.1)  
> 42. \[2506.12212\] Freer Arrows and Why You Need Them in Haskell \- arXiv, [https\://arxiv.org/abs/2506.12212](https://arxiv.org/abs/2506.12212)  
> 43. Freer Arrows and Why You Need Them in Haskell \- PDXScholar, [https\://pdxscholar.library.pdx.edu/cgi/viewcontent.cgi?article=1400\&context=compsci\_fac](https://pdxscholar.library.pdx.edu/cgi/viewcontent.cgi?article=1400&context=compsci_fac)  
> 44. Freer Arrows and Why You Need Them in Haskell \- arXiv, [https\://arxiv.org/pdf/2506.12212](https://arxiv.org/pdf/2506.12212)  
> 45. Freer Arrows and Why You Need Them in Haskell \- PDXScholar, [https\://pdxscholar.library.pdx.edu/compsci\_fac/394/](https://pdxscholar.library.pdx.edu/compsci_fac/394/)  
> 46. \#14832 \- A Calculus for Scoped Effects & Handlers, [https\://lmcs.episciences.org/14832](https://lmcs.episciences.org/14832)  
> 47. A Calculus for Scoped Effects & Handlers \- arXiv, [https\://arxiv.org/pdf/2304.09697](https://arxiv.org/pdf/2304.09697)  
> 48. Rows and Capabilities as Modal Effects (POPL 2026 \- POPL 2026, [https\://popl26.sigplan.org/details/POPL-2026-popl-research-papers/34/Rows-and-Capabilities-as-Modal-Effects](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/34/Rows-and-Capabilities-as-Modal-Effects)  
> 49. Modal Effect Types \- arXiv, [https\://arxiv.org/pdf/2407.11816](https://arxiv.org/pdf/2407.11816)  
> 50. Modal Effect Types \- The University of Edinburgh, [https\://homepages.inf.ed.ac.uk/slindley/papers/modal-effects-draft-october2024.pdf](https://homepages.inf.ed.ac.uk/slindley/papers/modal-effects-draft-october2024.pdf)  
> 51. Rows and Capabilities as Modal Effects \- The University of Edinburgh, [https\://homepages.inf.ed.ac.uk/slindley/papers/met-encodings-draft-july2025.pdf](https://homepages.inf.ed.ac.uk/slindley/papers/met-encodings-draft-july2025.pdf)  
> 52. Zero-Overhead Lexical Effect Handlers (SPLASH 2025 \- OOPSLA), [https\://2025.splashcon.org/details/OOPSLA/203/Zero-Overhead-Lexical-Effect-Handlers](https://2025.splashcon.org/details/OOPSLA/203/Zero-Overhead-Lexical-Effect-Handlers)  
> 53. Zero-Overhead Lexical Effect Handlers(Extended Version), [https\://cs.uwaterloo.ca/\~yizhou/papers/zero-oopsla2025-tr.pdf](https://cs.uwaterloo.ca/~yizhou/papers/zero-oopsla2025-tr.pdf)  
> 54. Modes as Skew-Semirings \- Anton Lorenzen, [https\://antonlorenzen.de/papers/skew-graded-modes.pdf](https://antonlorenzen.de/papers/skew-graded-modes.pdf)  
> 55. Sam Lindley \- Informatics Homepages Server, [https\://homepages.inf.ed.ac.uk/slindley/](https://homepages.inf.ed.ac.uk/slindley/)  
> 56. Mario Román, [https\://www\.marioroman.xyz/](https://www.marioroman.xyz/)  
> 57. An Equational Axiomatization of Dynamic Threads via Algebraic, [https\://arxiv.org/abs/2602.05850](https://arxiv.org/abs/2602.05850)  
> 58. An Equational Axiomatization of Dynamic Threads via Algebraic, [https\://www\.cs.ox.ac.uk/people/samuel.staton/papers/2026popl-threads.pdf](https://www.cs.ox.ac.uk/people/samuel.staton/papers/2026popl-threads.pdf)  
> 59. An Equational Axiomatization of Dynamic Threads via Algebraic, [https\://www\.researchgate.net/publication/399603526\_An\_Equational\_Axiomatization\_of\_Dynamic\_Threads\_via\_Algebraic\_Effects\_Presheaves\_on\_Finite\_Relations\_Labelled\_Posets\_and\_Parameterized\_Algebraic\_Theories](https://www.researchgate.net/publication/399603526_An_Equational_Axiomatization_of_Dynamic_Threads_via_Algebraic_Effects_Presheaves_on_Finite_Relations_Labelled_Posets_and_Parameterized_Algebraic_Theories)  
> 60. Effect Handler Oriented Programming: EHOP, [https\://effect-handlers.org/](https://effect-handlers.org/)  
> 61. String Diagrams for Premonoidal Categories, [https\://lmcs.episciences.org/15593/pdf](https://lmcs.episciences.org/15593/pdf)  
> 62. \#15593 \- String Diagrams for Premonoidal Categories, [https\://lmcs.episciences.org/15593](https://lmcs.episciences.org/15593)  
> 63. Towards direct models of classical logic, [https\://lcs.ios.ac.cn/\~locali2013/slides/locali2013-curien.pdf](https://lcs.ios.ac.cn/~locali2013/slides/locali2013-curien.pdf)  
> 64. Project-Team PI.R2 \- Inria, [https\://radar.inria.fr/rapportsactivite/RA2013/pi.r2/pi.r2.pdf](https://radar.inria.fr/rapportsactivite/RA2013/pi.r2/pi.r2.pdf)  
> 65. Grokking the Sequent Calculus (Functional Pearl) \- ResearchGate, [https\://www\.researchgate.net/publication/383150485\_Grokking\_the\_Sequent\_Calculus\_Functional\_Pearl](https://www.researchgate.net/publication/383150485_Grokking_the_Sequent_Calculus_Functional_Pearl)  
> 66. Compiling with the Sequent Calculus \| Request PDF \- ResearchGate, [https\://www\.researchgate.net/publication/414033383\_Compiling\_with\_the\_Sequent\_Calculus?\_tp=eyJjb250ZXh0Ijp7InBhZ2UiOiJzY2llbnRpZmljQ29udHJpYnV0aW9ucyIsInByZXZpb3VzUGFnZSI6bnVsbCwic3ViUGFnZSI6bnVsbH19](https://www.researchgate.net/publication/414033383_Compiling_with_the_Sequent_Calculus?_tp=eyJjb250ZXh0Ijp7InBhZ2UiOiJzY2llbnRpZmljQ29udHJpYnV0aW9ucyIsInByZXZpb3VzUGFnZSI6bnVsbCwic3ViUGFnZSI6bnVsbH19)