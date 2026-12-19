\` tag, plain markdown prose).

* Do NOT append "Would you like me to do a more in-depth research instead and propose a research plan?" because we are *executing* the approved research plan directly.  
* Strictly follow \[cite: source\_id\] citation format from the provided Research Notes snippets\! Never invent source IDs. Never place citations inside fenced code blocks.  
* Use LaTeX strictly for mathematical expressions (\$...\$ or \$\$...\$\$, no whitespace inside delimiters).  
* Single spaces around table pipes \|.  
* No internal meta-language ("snippets", "research material", etc.).

Let's map every key source ID from the Research Notes provided in the prompt:

* source: 5 \-\> nadiverse-vision-latest.md (ARCHITECTURE.md, CHARTER.md, README.md, ADR-0001 polytropos over TTG for OrganIR TP-FRANK-Q03-007..010, ADR-0002 proarrow / gargamelle).  
* source: 36 \-\> frankenstein details (MLIR/C11 backends, RowMorph fusion & identity deforestation in Frankenstein.Opt.EGraph, Frankenstein.Core.Types 4-stratum partition for post-Q03.1 migration to polytropos).  
* source: 1522, 1554 \-\> penelope docs/TUTORIAL.md (ConstructorIndex @"kv" ef resolved to unboxed Word\# by polytropos-plugin, (m,n,k,r)\-ary polycategorical engine, Record frames, Route/RowMorph).  
* source: 1734, 1822, 1845, 1914 \-\> polytropos docs/TUTORIAL.md (Rep layout {-\# UNPACK \#-} \!Word \!(SmallArray (f Any)), repTag, repVals, FieldIndex, ConstructorIndex, SubRow, SubSum, HasField, projectRecord, widenVariant, narrowVariant, peel @"label", eliminate, eliminateUniformM, eliminateM, REC/VAR/REC\_UPD via parsedResultAction only in loaded modules not raw ghci\> prompt, KnownHash not mentioned in tutorial).  
* source: 1735, 1740, 1918, 1919 \-\> Hackage reverse dependencies (polytropos-plugin 23, polytropos-core 37, gargamelle-effect, polytropos-aeson, polytropos-cassava, polytropos-dhall, polytropos-openapi3, polytropos-persistent).  
* source: 1737, 1916 \-\> polytropos-plugin 0.1.0.3 README (FieldIndex, ConstructorIndex, RowEq, RowShow, RowEqSum, RowShowSum, AllFields; cross-GHC support GHC 9.6 through GHC 9.14 via internal compatibility shims).  
* source: 1742, 1917 \-\> gargamelle GitHub repo (uses polytropos / plugin, builds cleanly on GHC 9.14.1 with Cabal 3.18).  
* source: 1743, 1744, 1750, 1881 \-\> Toohey, Chen, Jamalzadeh, & Xie, *Extensible Data Types with Ad-Hoc Polymorphism*, POPL 2026 (λ^ρ\_⇒ elaborating to F^{⊗⊕}\_ω, All Eq r / All Show r, ind, \<\~, ⊙, Split, duplicate-label flexibility concatConcrete vs. scoped rows, mechanized in Lean 4: target type-safety Theorems 4.4/4.5, elaboration soundness Theorems 5.1/5.2).  
* source: 1753, 1754, 1755, 1902, 1904, 1905 \-\> Fan, Parreaux, & Xie, *Modular Type Safety for Traits with Extensible Variants and Deep Pattern Matching*, OOPSLA 2026 (Boolean-algebraic subtyping, traits, extensible variants, deep pattern matching).  
* source: 1763, 1764, 1770, 1900 \-\> Laurent, Donat-Bouillud, Křikava, & Vitek, *Revisiting Row Polymorphism for Set-Theoretic Types*, OOPSLA 2026 (Boolean combinations of option types and row variables in tails, per-field unions mix, tallying Theorems 3.14 Soundness & 3.15 Completeness, SSTT in OCaml / MLsem).  
* source: 1771, 1772 \-\> Morris & McKinna, *Abstracting Extensible Data Types; Or, Rows By Any Other Name*, POPL 2019 (Rose, monoidal row theory, containment ≲, combination ⊙ \~).  
* source: 1773, 1809, 1810, 1811, 1812 \-\> Hubers & Morris, ICFP 2023 (\$R\_\\omega\$, Agda-mechanized denotational semantics for stratified \$R\_\\omega\$) & arXiv:2410.11742 (\$R\_{\\omega\\mu}\$, recursive types & functions, Agda-mechanized).  
* source: 1781, 1782, 1783, 1785, 1786, 1790 \-\> Garrigue (1998/2000/2002/2006) — polymorphic variants, private row types, deep pattern matching, Coq-certified implementation of Core ML with structural polymorphism and recursive types (soundness, principality, stack-based interpreter correctness); Rémy & Vouillon.  
* source: 1791, 1792 \-\> van der Rest & Poulsen, *Types and Semantics for Extensible Data Types*, APLAS 2023 (native initial algebra semantics).  
* source: 1799, 1800, 1821 \-\> Toohey, Jamalzadeh, & Xie, *Record Types Everywhere*, arXiv:2610.27519 (Oct 2026, Lean 4-mechanized \$\\lambda\_{\\rho\\vdash}\$, unifying Leijen and Rémy duplicate-label approaches, first-class environments, named/optional args, mutable refs, Theorem 5.1 interpreter equivalence).  
* source: 1802, 1808, 1824, 1848, 1898, 1915 \-\> polytropos docs/notes/RELATED\_WORK\_AND\_PRIOR\_ART.md (vinyl \$O(N^{2.8})\$ \>2M lines Core 804 MB RSS at \$N=100\$ vs. polytropos \$O(N^{1.03})\$ 122x Core reduction; superrecord \>30 fields timeout; row-types stuck type families; extensible; open-adt/world-peace \$O(N)\$ Peano tags; GHC.Generics \$O(2^N)\$ metadata explosion; large-records/large-anon/large-generics strictly single-constructor records-only; generics-sop/sop-core; effectful/polysemy/kernmantle ports; OCaml Tvariant 31-bit hashes vs. 64-bit FNV-1a KnownHash; polytropos-generics 2D dictionary matrix SmallArray (SmallArray (DictAny c))).  
* source: 1803, 1839, 1840, 1841, 1843, 1844, 1880, 1882, 1913 \-\> polytropos README, AGENTS.md, docs/INDEX.md (POLYTROPOS\_DESIGN.md D1–D10, §4 answered, §7 Q1–Q3 closed, Q4 DictAny fate nuanced, Q5 large-anon coexistence open; OCAML\_ROW\_TAIL\_SUBTYPE\_MECHANISM.md; ROW\_ROLE\_JUDGEMENT\_SKETCH.md; ROW\_ROLE\_DEFNS\_DRAFT.ott; REVIEWER\_WFU\_ARGUMENT.md; ADOPTION\_BARRIERS\_AND\_MITIGATIONS.md; transcripts/gemini-large-data-hybrid-variant-records-spec.md marked inconsistent; GHC 9.14 / Cabal 3.18; HLS autocompletion/hover/QuickFix).  
* source: 1807, 1850, 1866, 1867, 1885, 1886, 1887, 1912 \-\> GHC TcPlugin API (EvTerm, EvExpr (Coercion co), UnivCo (PluginProv "my-plugin" gcvs) role t1 t2, uco\_deps must mention gco for soundness\!), Breitner et al. *Safe Zero-Cost Coercions for Haskell* (nominal, representational, phantom roles).  
* source: 1820 \-\> polytropos-core 0.1.0.3 diff (unsafeCoerce strictly encapsulated inside proven plugin-driven invariants, SmallArray).  
* source: 1852, 1853, 1854, 1855 \-\> ghc-tcplugin-api (0.19.0.0 / 0.20.1.0, active adoption in ghc-typelits-extra and ghc-typelits-natnormalise).  
* source: 1856, 1857, 1858, 1859, 1860, 1861 \-\> OCaml hash\_variant (31-bit signed integer on 32-bit / 63-bit on 64-bit, collision only matters within a single polymorphic variant type, non-flattened multi-arg polymorphic variant blocks).  
* source: 1868, 1869, 1897 \-\> Well-Typed large-records / large-anon (roles, Coercible, unsafeCoerce, Dict, reflectSubRow).  
* source: 1888, 1889, 1890 \-\> Daan Leijen, *Extensible records with scoped labels* (TFP 2005 — duplicate labels allowed and retained, leftmost projection, vs. Rémy overwriting).

Let's structure the answer cleanly across all 7 approved workstreams, with crisp prose, comparison tables, exact formulas, and zero fluff. Every claim will be strictly grounded in our notes with \[cite: source\_id\]. Let's write it out\!Executing the seven-workstream research plan on **Polytropos** confirms that its core contribution—collapsing products, sums, nominal declarations, and structural rows into one flat SmallArray \+ unboxed Word tag representation driven by a GHC TcPlugin—is well differentiated from both classic Haskell libraries and the 2026 wave of row-polymorphism papers1. At the same time, inspecting the documentation, GHC’s TcPlugin coercion rules, and OCaml’s hashing model surfaces **concrete specification drifts and soundness hazards** that should be resolved before formalization or publication.

### **1\. Audit of Polytropos’s Implementation, Internal Specs, and Ecosystem Footprint**

* **Unified Runtime Representation (Rep):** Both records and open variants share one layout3:

```
data Rep (f :: Type -> Type) a = Rep
  {-# UNPACK #-} !Word
  !(SmallArray (f Any))
```

For products, the tag is statically 0; for sums, it holds the active constructor tag1. polytropos-generics pairs this with a **2D dictionary matrix** (SmallArray (SmallArray (DictAny c))), indexed in \$O(1)\$ by constructor tag (outer array) and field slot (inner array)1.

* **Plugin Constraint Surface (Polytropos.Plugin):** Supports GHC 9.6 through GHC 9.14 via internal compatibility shims4. The TcPlugin solves FieldIndex, ConstructorIndex, SubRow, SubSum, HasField, RowEq, RowShow, RowEqSum, RowShowSum, and AllFields3, emitting literal array indices and lookup tables into Core rather than recursive type-level searches3. Its empirical benchmarks report linear compile-time scaling (\$O(N)\$ with a 1.03 exponent; 122× Core size reduction vs. vinyl’s \$O(N^{2.8})\$ blowup of \$\>2,000,000\$ lines of Core and 804 MB RSS at \$N=100\$)1.  
* **Source-Plugin Sugar Limitation:** REC, VAR, and REC\_UPD are lowered by GHC’s source plugin (parsedResultAction), which runs only on compiled modules (.hs files, :load, cabal repl) and is bypassed on statements typed directly at the raw ghci\> prompt, where callers must use \#label combinators (insertField, recordField, setField, injectVariant)3.  
* **Internal Spec Status & Drifts Discovered:**  
  * **Tag representation drift:** docs/notes/RELATED\_WORK\_AND\_PRIOR\_ART.md specifies 64-bit FNV-1a hashes synthesized via KnownHash for \$O(1)\$ constructor dispatch1, whereas docs/TUTORIAL.md describes positional constructor indices remapped via plugin-emitted lookup tables in widenVariant and never mentions KnownHash3.  
  * **Open design questions:** Per docs/INDEX.md, POLYTROPOS\_DESIGN.md has §4 answered and §7 Q1–Q3 closed, while **Q4 (DictAny fate)** remains *nuanced* and **Q5 (polytropos/large-anon coexistence)** remains *open*5. One archived transcript (gemini-large-data-hybrid-variant-records-spec.md) is explicitly flagged inconsistent5.  
  * **Existing formal drafts:** docs/notes/ROW\_ROLE\_DEFNS\_DRAFT.ott, docs/notes/ROW\_ROLE\_JUDGEMENT\_SKETCH.md, docs/notes/REVIEWER\_WFU\_ARGUMENT.md, and docs/notes/OCAML\_ROW\_TAIL\_SUBTYPE\_MECHANISM.md are all in draft stage2.  
*   
* **Ecosystem Footprint:** polytropos-core has 37 reverse dependencies and polytropos-plugin has 23 reverse dependencies on Hackage6, actively powering penelope, gargamelle (building cleanly on GHC 9.14.1 / Cabal 3.18), polytropos-aeson, polytropos-cassava, polytropos-dhall, polytropos-openapi3, polytropos-persistent, and frankenstein’s OrganIR migration (ADR-0001)3.

### **2\. Comparison Against Foundational and 2023–2026 Row-Polymorphism Lineages**

| System / Paper | Mechanism & Formal Guarantees | Runtime Representation | Overlap & Contrast With Polytropos |
| :---- | :---- | :---- | :---- |
| **OCaml Polymorphic Variants** (Rémy 1989; Garrigue 1998–2006) | Unified Tvariant { row\_fields; row\_more; closed; fixed }; Coq-certified Core ML soundness, principality, and stack interpreter correctness1. | Separate block encodings for variants vs. objects; multi-arg polymorphic variant payloads are *not* flattened (stored as a pair in field 1\)2. | Polytropos adapts open/closed tail unification1 but collapses products and sums into one flat Rep (Word \+ SmallArray) with flattened slots2. |
| **Rose, \$R\_\\omega\$, \$R\_{\\omega\\mu}\$** (Morris & McKinna, POPL '19; Hubers & Morris, ICFP '23 & arXiv:2410.11742) | Qualified-type monoidal rows with containment (\$\\lesssim\$), concatenation (\$\\odot \\sim\$), and row functor map (\$-^\\star\$); \$R\_\\omega\$ and \$R\_{\\omega\\mu}\$ mechanized in Agda14. | Core calculus targeting Hindley–Milner / System \$F\_\\omega\$ records (\$\\Pi\$) and variants (\$\\Sigma\$)14. | Expressively stronger row-concatenation algebra with Agda metatheory15; Polytropos trades arbitrary concatenation polymorphism for GHC TcPlugin \$O(N)\$ scaling and flat arrays1. |
| **Extensible Data Types** (van der Rest & Poulsen, APLAS '23) | Native initial-algebra semantics for extensible data types18. | Core calculus. | Clean semantic basis for recursive open ADTs (relevant to OrganIR Expr recursion), without GHC plugin engineering. |
| **Extensible Data Types with Ad-Hoc Polymorphism** (Toohey, Chen, Jamalzadeh & Xie, POPL '26) | \$\\lambda^\\rho\_\\Rightarrow\$ elaborating to \$F^{\\otimes\\oplus}\_\\omega\$ via dictionary passing; introduces (All Eq r) / (All Show r) and row fold ind; **Lean 4** mechanized (target safety Thms. 4.4–4.5; elaboration soundness Thms. 5.1–5.2)20. | Type-level lists and mappings over \$\\otimes\$ (products) and \$\\oplus\$ (sums)20. | **Closest theoretical peer to AllFields / RowEq / RowShow**4. Polytropos compiles ad-hoc row constraints to a flat 2D SmallArray dictionary matrix via TcPlugin rather than standalone dictionary passing1. |
| **Record Types Everywhere** (Toohey, Jamalzadeh & Xie, arXiv:2610.27519, Oct '26) | Record calculus \$\\lambda\_{\\rho\\vdash}\$ unifying Leijen and Rémy duplicate labels, first-class environments, named/optional args, and mutable refs; **Lean 4** mechanized (incl. Thm. 5.1 interpreter equivalence)22. | Interpreted record calculus. | Direct reference for resolving duplicate-label semantics cleanly across Polytropos’s rows. |
| **Traits with Extensible Variants** (Fan, Parreaux & Xie, OOPSLA '26) | Boolean-algebraic subtyping \+ traits \+ extensible variants \+ deep pattern matching24. | OO/trait-based language calculus. | Deeper pattern matching than Polytropos’s shallow peel @"label" view patterns3; orthogonal to GHC Core scaling. |
| **Set-Theoretic Row Polymorphism** (Laurent, Donat-Bouillud, Křikava & Vitek, OOPSLA '26) | Arbitrary Boolean formulas of option types and row variables in tails (\$\\{\\mid \\rho\_1 \\vee \\rho\_2\\}\$); tallying soundness (Thm. 3.14) and completeness (Thm. 3.15)26. | Implemented in OCaml (SSTT / MLsem) for dynamic languages like R26. | Worst-case exponential tallying solver26 targets dynamic-language inference rather than linear \$O(N)\$ static compilation in GHC1. |
| **Haskell Libraries** (large-records, large-anon, large-generics, vinyl, superrecord, row-types, extensible, open-adt, generics-sop) | vinyl (\$O(N^{2.8})\$ linked list), superrecord (symbol-list sort timeout \$\>30\$ fields), row-types (Leijen calculus, stuck type families), open-adt (\$O(N)\$ Peano tags), GHC.Generics (\$O(2^N)\$ metadata)1. | Well-Typed pioneered SmallArray (f Any) \+ TcPlugin literal indices and Dict reflection1. | large-records and large-anon are **strictly single-constructor (records-only)** with 1D dictionary vectors1; Polytropos unifies products \+ sums with a 2D dictionary matrix1. |

### **3\. The GHC TcPlugin, unsafeCoerce, and Core Role/Coercion Soundness Boundary**

Because Polytropos runs inside GHC’s constraint solver rather than as a standalone compiler, its soundness proof must specifically target **three GHC-internal trust mechanisms**:

1. **TcPlugin Evidence & UnivCo Dependencies (uco\_deps):** A GHC TcPlugin discharges wanted constraints by returning EvTerm terms—for equality constraints, EvExpr (Coercion co)—and may invoke UnivCo (PluginProv "polytropos" gcvs) role t1 t229. As GHC’s own GHC.Core.TyCo.Rep warns, **every given coercion gco relied upon by the plugin must be explicitly listed in uco\_deps**31. Omitting a dependency allows GHC’s optimizer to float a coerced expression *above* the pattern match that brought the given evidence into scope, causing unsoundness (runtime segfaults) even if every individual row calculation is mathematically true.  
2. **Encapsulated unsafeCoerce Over Rep:** polytropos-core (0.1.0.3) explicitly states that unsafeCoerce is encapsulated inside plugin-driven invariants over SmallArray (f Any)32. Any bug in offset calculation (FieldIndex, SubRow), tag remapping (ConstructorIndex, SubSum, widenVariant, narrowVariant), or 2D dictionary lookup (AllFields)3 bypasses GHC Core Lint completely because Core only sees Any pointers and literal Word\# indices.  
3. **Interaction With GHC Roles (nominal, representational, phantom) & Coercible:** As Breitner et al.’s *Safe Zero-Cost Coercions for Haskell* established, Coercible permits zero-cost casts only along representational (\~R\#) equality, protecting nominal invariants (type families, GADTs, keyed maps)33. OCaml’s subtype\_row / unify\_row has no equivalent mechanism. In ROW\_ROLE\_DEFNS\_DRAFT.ott2, three specific hazards must be ruled out:  
   * Marking Rep's row parameter representational directly would allow coerce between rows with the same field types in different orders (or different field names\!) without running projectRecord or updating offsets.  
   * For RecordF f r, coercing f across a newtype is sound only when f’s role is representational *and* every field in r respects its own role (nominal fields must block coercion of the enclosing row).  
   * Row-tail unification must never emit a representational UnivCo that erases a nominal type-family index carried inside a nominal-structural hybrid type2.

### **4\. Tag Coherence, Duplicate-Label Semantics, and Exhaustiveness**

* **Tag Coherence (KnownHash vs. Positional Lookup Tables):** In OCaml, hash\_variant hashes constructor names to 31-bit (or 63-bit) integers, and collisions only matter when *two colliding tags coexist in the same polymorphic variant type*12. Polytropos’s two documented schemes have sharply different soundness profiles:  
  * *Positional lookup remapping* (described in TUTORIAL.md3) eliminates hash collisions by construction, requiring only a proof that widenVariant’s plugin-emitted tag map is injective and matches narrowVariant’s partial inverse.  
  * *64-bit FNV-1a KnownHash* (described in RELATED\_WORK\_AND\_PRIOR\_ART.md1) avoids remapping tables on open dispatch, but makes collision freedom a **probabilistic** property unless Polytropos.Plugin explicitly checks pairwise hash distinctness across every closed/linked variant row. Reconciling the two docs around one canonical tag representation is a prerequisite for formalization.  
*   
* **Duplicate-Label Semantics:** In row calculi, duplicate labels follow either **Leijen’s scoped labels** (both retained; leftmost shadows earlier field36, or rightmost as in some variants37) or **Rémy’s overwriting / strict uniqueness** (as enforced by concatConcrete in Toohey et al. POPL '2620, and unified with scoped rows in arXiv:2610.2751923). Polytropos must lock down one explicit rule (strict label uniqueness for OrganIR AST safety is cleanest) and ensure SubRow, SubSum, projectRecord, and setField all agree when a row contains repeated labels.  
* **Exhaustiveness of Elimination:** peel @"label" splits a Variant into Right val or Left rest (removing "label" from the row type)3, while eliminate / eliminateUniformM / eliminateM consume a REC record of handlers3. You need a simple inductive completeness property confirming that closing a variant with Void / empty row after peeling (or matching a handler record whose label set equals the variant row) covers every valid runtime Word tag.

### **5\. Minimal Mechanization and Proof Roadmap**

Because you have done no proofs yet, focus strictly on **four compact, load-bearing theorems** (in Lean 4 or Rocq—matching Toohey et al.21 and tessera7) rather than formalizing all of GHC:

| Priority | Theorem / Proof Artifact | What It Protects | Closest Template |
| :---- | :---- | :---- | :---- |
| **1 (Immediate)** | **Rep Erasure & TcPlugin Evidence Soundness:** Prove for a small core calculus mirroring Rep that plugin-synthesized indices (FieldIndex, ConstructorIndex, SubRow, SubSum, AllFields) preserve runtime payload types under unsafeCoerce3. | Prevents segfaults and silent type confusion across all 37 polytropos-core consumers6. | Toohey et al. POPL '26 Lean 4 elaboration soundness (Thms. 5.1–5.2)20; units-of-measure TcPlugin soundness38. |
| **2 (High)** | **Row-Role & UnivCo Soundness (ROW\_ROLE\_DEFNS\_DRAFT.ott):** Prove that row-tail unification respects System FC nominal / representational / phantom roles and that every emitted UnivCo records all required uco\_deps2. | Eliminates unsound Coercible / GND casts in hybrid nominal-structural types2. | Breitner et al. *Safe Zero-Cost Coercions*33 \+ ROW\_ROLE\_DEFNS\_DRAFT.ott2. |
| **3 (High)** | **Tag-Injectivity & widenVariant / narrowVariant Round-Trip:** Prove narrowVariant (widenVariant v) \= Just v and zero silent tag aliasing (either positional injectivity or compile-time collision rejection)3. | Soundness of open-variant passing across OrganIR compiler passes (ADR-0001)7. | Garrigue's Coq-certified structural polymorphism11. |
| **4 (Medium)** | **Exhaustiveness & Label-Uniqueness Preservation:** Prove peel / eliminate cover all active tags and SubRow/SubSum preserve label uniqueness3. | Guarantees unresolved hole variants cannot slip past compiler pass narrowing3. | Toohey et al. arXiv:2610.2751923. |

**What You Can Safely Defer:** Garrigue-style **principality of type inference**11, **set-theoretic tallying** (Laurent et al. OOPSLA '2626), and **deep pattern-matching Boolean subtyping** (Fan et al. OOPSLA '2625).

### **6\. Deployment Across the Nadiverse and Ingolstadt**

* **frankenstein / OrganIR (ADR-0001):** Complete TP-FRANK-Q03-007..010 migrating the 4-stratum Frankenstein.Core.Types AST onto polytropos open ADTs7. Use peel @"hole" as the static gate guaranteeing front-end holes cannot reach MLIR/C11 backends3, and align Rep slot indices with Frankenstein.Opt.EGraph’s RowMorph frame permutations (composePerm, isIdentityPerm)39.  
* **penelope:** Keep polytropos-plugin compiling ConstructorIndex @"label" ef directly to unboxed Word\# literals for Penelope’s effect dispatch and flat Record input/output frames40.  
* **gargamelle:** Track polytropos-core’s unsafeCoerce invariants explicitly inside gargamelle’s anti-Gettier witness model as test-backed until Theorems 1–3 are mechanized7.  
* **Operational Hardening (Addressing ADR-0001 Risks):**  
  * Migrate polytropos-plugin onto ghc-tcplugin-api (now at 0.20.x and used by ghc-typelits-extra and ghc-typelits-natnormalise41) to reduce compatibility-shim breakage across future GHC releases4.  
  * Settle POLYTROPOS\_DESIGN.md §7 **Q4 (DictAny fate)** and **Q5 (large-anon coexistence)**5, and unify the KnownHash vs. positional-tag docs1.  
  * Keep HLS hover summaries readable and document the raw ghci\> source-plugin workaround clearly for contributors2.

### **7\. Novelty Claims, Reviewer Objections, and the Publishable Frontier**

#### **Expected Reviewer Objections (and Defenses)**

* *“How does this differ from large-records / large-anon?”* **Defense:** Well-Typed’s libraries are strictly single-constructor (records-only) with 1D dictionary vectors1; Polytropos unifies products and sums (Rep) with a 2D dictionary matrix and demonstrates scaling on a multi-pass compiler AST (OrganIR), not just database DTOs1.  
* *“Toohey et al. (POPL '26) already proved All Eq r over rows in Lean 4.”* **Defense:** Toohey et al. design a standalone calculus \$\\lambda^\\rho\_\\Rightarrow\$ with dictionary-passing elaboration20; Polytropos solves AllFields / RowEq / RowShow inside **GHC** via a TcPlugin emitting flat 2D SmallArray dictionary matrices at \$O(N)\$ Core cost1.  
* *“You have unsafeCoerce in a TcPlugin—how do we know it’s sound?”* **Defense:** Acknowledge that pre-mechanization testing is insufficient for POPL/ESOP; deliver Theorems 1–3 (specifically including uco\_deps discipline31 and System FC roles33).

#### **Two-Paper Publication Roadmap**

| Paper & Target Venues | Sharpest Unclaimed Contribution | Competing Papers to Differentiate | Minimal Proof & Evaluation Bar |
| :---- | :---- | :---- | :---- |
| **Paper T1 (ICFP / Haskell Symposium / OOPSLA)** *Fastest Ship* | **Four-Quadrant Open ADTs in GHC:** Unified Word \+ SmallArray Rep, 2D dictionary matrix (polytropos-generics), and TcPlugin AllFields compilation replacing *Trees That Grow* in a real multilingual compiler (OrganIR). | large-records / large-anon / large-generics1; *Trees That Grow*7; vinyl / superrecord / row-types / generics-sop1; Toohey et al. POPL '2620. | Resolve KnownHash vs. positional-tag drift; finish ADR-0001 OrganIR migration (TP-FRANK-Q03-007..010); benchmark compile time, Core lines, RSS, and pass throughput against TTG, vinyl, generics-sop, and large-records. |
| **Paper T2 (POPL / ESOP / CPP)** *Core Soundness* | **Sound Structural Rows for System FC:** Complete ROW\_ROLE\_DEFNS\_DRAFT.ott bridging OCaml row tails with GHC Core roles (nominal/representational/phantom), UnivCo uco\_deps hygiene, and verified TcPlugin erasure. | Garrigue (Coq-certified ML)11; Hubers & Morris (\$R\_\\omega\$/\$R\_{\\omega\\mu}\$, ICFP '23 / '24)15; Toohey et al. (POPL '26 & arXiv:2610.27519)20; Fan et al. (OOPSLA '26)25; Breitner et al.33. | Lean 4 or Rocq mechanization of Theorems 1–4 (Rep erasure soundness, row-role safety, tag injectivity/round-trip, and exhaustiveness/label uniqueness). |

Shipping **Paper T1** first leverages your existing Hackage ecosystem (37 polytropos-core reverse dependencies6) and active OrganIR migration7 without waiting on full System FC mechanization, while **Paper T2** upgrades ROW\_ROLE\_DEFNS\_DRAFT.ott2 into a standalone, peer-reviewed soundness guarantee for the entire Nadiverse foundation layer.

#### **Referenzen**

1. polytropos/docs/notes/RELATED\_WORK\_AND\_PRIOR\_ART.md at, [https\://github.com/NadiaYvette/polytropos/blob/master/docs/notes/RELATED\_WORK\_AND\_PRIOR\_ART.md](https://github.com/NadiaYvette/polytropos/blob/master/docs/notes/RELATED_WORK_AND_PRIOR_ART.md)  
2. NadiaYvette/polytropos: Row-polymorphic / open algebraic ... \- GitHub, [https\://github.com/NadiaYvette/polytropos](https://github.com/NadiaYvette/polytropos)  
3. polytropos/docs/TUTORIAL.md at master \- GitHub, [https\://github.com/NadiaYvette/polytropos/blob/master/docs/TUTORIAL.md](https://github.com/NadiaYvette/polytropos/blob/master/docs/TUTORIAL.md)  
4. polytropos-plugin-0.1.0.3 / README.md \- hdiff, [https\://hdiff.luite.com/file/polytropos-plugin/0.1.0.3/README.md](https://hdiff.luite.com/file/polytropos-plugin/0.1.0.3/README.md)  
5. [https\://github.com/NadiaYvette/polytropos/blob/master/docs/INDEX.md](https://github.com/NadiaYvette/polytropos/blob/master/docs/INDEX.md)  
6. Reverse Dependencies \- Hackage dependency monitor, [https\://packdeps.haskellers.com/reverse](https://packdeps.haskellers.com/reverse)  
7. nadiverse-vision-latest.md  
8. gargamelle-effect :: Licenses, [https\://packdeps.haskellers.com/licenses/gargamelle-effect](https://packdeps.haskellers.com/licenses/gargamelle-effect)  
9. NadiaYvette/gargamelle: Categorical Institutions, Sheaf-Gated, [https\://github.com/NadiaYvette/gargamelle](https://github.com/NadiaYvette/gargamelle)  
10. Reverse dependencies for bytestring, [https\://packdeps.haskellers.com/reverse/bytestring](https://packdeps.haskellers.com/reverse/bytestring)  
11. A certified implementation of ML with structural polymorphism and, [https\://scispace.com/pdf/a-certified-implementation-of-ml-with-structural-5bbkkbp7bv.pdf](https://scispace.com/pdf/a-certified-implementation-of-ml-with-structural-5bbkkbp7bv.pdf)  
12. Interfacing C with OCaml, [https\://ocaml.org/manual/3.12/manual032.html](https://ocaml.org/manual/3.12/manual032.html)  
13. Chapter 22 Interfacing C with OCaml, [https\://ocaml.org/manual/5.1/intfc.html](https://ocaml.org/manual/5.1/intfc.html)  
14. Abstracting Extensible Data Types \- KU ScholarWorks, [https\://kuscholarworks.ku.edu/server/api/core/bitstreams/53e61442-053f-4a09-b385-18fee539a09c/content](https://kuscholarworks.ku.edu/server/api/core/bitstreams/53e61442-053f-4a09-b385-18fee539a09c/content)  
15. Abstracting Extensible Recursive Functions \- arXiv, [https\://arxiv.org/pdf/2410.11742](https://arxiv.org/pdf/2410.11742)  
16. arXiv:2307.08759v2 \[cs.PL\] 20 Jul 2023, [https\://arxiv.org/pdf/2307.08759](https://arxiv.org/pdf/2307.08759)  
17. J. Garrett Morris, [https\://jgbm.github.io/](https://jgbm.github.io/)  
18. Types and Semantics for Extensible Data Types (Extended Version), [https\://arxiv.org/abs/2309.14985](https://arxiv.org/abs/2309.14985)  
19. Types and Semantics for Extensible Data Types · Casper Bach, [https\://casperbp.net/papers/types-and-semantics-for-extensible-data-types.html](https://casperbp.net/papers/types-and-semantics-for-extensible-data-types.html)  
20. Extensible Data Types with Ad-Hoc Polymorphism \- mtoohey, [https\://mtoohey.com/papers/popl26.pdf](https://mtoohey.com/papers/popl26.pdf)  
21. Ningning Xie, [https\://xnning.github.io/](https://xnning.github.io/)  
22. Ningning Xie \- dblp, [https\://dblp.org/pid/217/4747](https://dblp.org/pid/217/4747)  
23. [https\://arxiv.org/pdf/2610.27519](https://arxiv.org/pdf/2610.27519)  
24. Modular Type Safety for Traits with Extensible Variants and Deep, [https\://2026.splashcon.org/details/oopsla-2026/140/Modular-Type-Safety-for-Traits-with-Extensible-Variants-and-Deep-Pattern-Matching](https://2026.splashcon.org/details/oopsla-2026/140/Modular-Type-Safety-for-Traits-with-Extensible-Variants-and-Deep-Pattern-Matching)  
25. Modular Type Safety for Traits with Extensible Variants and Deep, [https\://cse.hkust.edu.hk/\~parreaux/publication/oopsla26b/](https://cse.hkust.edu.hk/~parreaux/publication/oopsla26b/)  
26. [https\://www\.pdonatbouillud.com/publication/laurent-2026-row-polymorphism/laurent-revisiting-row-poly-oopsla-2026.pdf](https://www.pdonatbouillud.com/publication/laurent-2026-row-polymorphism/laurent-revisiting-row-poly-oopsla-2026.pdf)  
27. Well-Typed, [https\://well-typed.com/blog/aux/files/icfp-2021/hiw-2021\_edsko.pdf](https://well-typed.com/blog/aux/files/icfp-2021/hiw-2021_edsko.pdf)  
28. large-anon: Practical scalable anonymous records for Haskell, [https\://well-typed.com/blog/2022/04/large-anon/](https://well-typed.com/blog/2022/04/large-anon/)  
29. 7\. Extending and using GHC as a Library \- downloads for Haskell.org, [https\://downloads.haskell.org/ghc/latest/docs/users\_guide/extending\_ghc.html](https://downloads.haskell.org/ghc/latest/docs/users_guide/extending_ghc.html)  
30. 7\. Extending and using GHC as a Library \- Haskell.org, [https\://ghc.gitlab.haskell.org/ghc/doc/users\_guide/extending\_ghc.html](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/extending_ghc.html)  
31. GHC.Core.TyCo.Rep \- downloads for Haskell.org, [https\://downloads.haskell.org/\~ghc/9.12.5-rc5/docs/libraries/ghc-9.12.4.20261118/src/GHC.Core.TyCo.Rep.html](https://downloads.haskell.org/~ghc/9.12.5-rc5/docs/libraries/ghc-9.12.4.20261118/src/GHC.Core.TyCo.Rep.html)  
32. polytropos-core-0.1.0.3 diff — hdiff, [https\://hdiff.luite.com/diff/polytropos-core/0.1.0.2/0.1.0.3](https://hdiff.luite.com/diff/polytropos-core/0.1.0.2/0.1.0.3)  
33. Safe zero-cost coercions for Haskell \| Request PDF \- ResearchGate, [https\://www\.researchgate.net/publication/305713868\_Safe\_zero-cost\_coercions\_for\_Haskell](https://www.researchgate.net/publication/305713868_Safe_zero-cost_coercions_for_Haskell)  
34. Tutorial \| PDF \| Copyright \| Software Development \- Scribd, [https\://www\.scribd.com/document/522809741/tutorial](https://www.scribd.com/document/522809741/tutorial)  
35. Ppx rewriter with global state on all compilation units \- discuss OCaml, [https\://discuss.ocaml.org/t/ppx-rewriter-with-global-state-on-all-compilation-units/18344](https://discuss.ocaml.org/t/ppx-rewriter-with-global-state-on-all-compilation-units/18344)  
36. Extensible records with scoped labels \- Microsoft, [https\://www\.microsoft.com/en-us/research/wp-content/uploads/2016/02/scopedlabels.pdf](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/scopedlabels.pdf)  
37. Extensible records with scoped labels \- ResearchGate, [https\://www\.researchgate.net/publication/221335526\_Extensible\_records\_with\_scoped\_labels](https://www.researchgate.net/publication/221335526_Extensible_records_with_scoped_labels)  
38. A typechecker plugin for units of measure: domain ... \- SciSpace, [https\://scispace.com/pdf/a-typechecker-plugin-for-units-of-measure-domain-specific-1ktvkfevau.pdf](https://scispace.com/pdf/a-typechecker-plugin-for-units-of-measure-domain-specific-1ktvkfevau.pdf)  
39.   
40. penelope/docs/TUTORIAL.md at master \- NadiaYvette \- GitHub, [https\://github.com/NadiaYvette/penelope/blob/master/docs/TUTORIAL.md](https://github.com/NadiaYvette/penelope/blob/master/docs/TUTORIAL.md)  
41. ghc-typelits-extra :: Stackage Server, [https\://www\.stackage.org/nightly-2026-12-13/package/ghc-typelits-extra-0.5.4](https://www.stackage.org/nightly-2026-12-13/package/ghc-typelits-extra-0.5.4)  
42. Haskell ecosystem activities report: June–August 2025 \- Well-Typed, [https\://well-typed.com/blog/2025/09/haskell-ecosystem-report-june-august-2025/](https://well-typed.com/blog/2025/09/haskell-ecosystem-report-june-august-2025/)  
43. download as TXT \- DistroWatch.com, [https\://distrowatch.com/resource/nixos/nixos-unstable.txt](https://distrowatch.com/resource/nixos/nixos-unstable.txt)