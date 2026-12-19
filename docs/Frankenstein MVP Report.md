tag). \* Is this an obvious follow-up or a non-obvious passthrough? It's directly asking about the state offrankenstein based on the internal research notes (source: 5, source: 36, source: 1920, source: 1921, source: 1922, source: 1923, source: 1924). We should answer directly and concisely, well-structured, citing strictly \[cite: source\_id\], and since it's directly grounded in the uploaded frankenstein\` codebase notes and report context (not requesting a broad new external literature survey), we do NOT need to tack on the research offer.

> 2. **Extract Key Facts Strictly From Available Snippets:**  
   * **What "MVP" already means in the frankenstein repo (source: 1923):**  
     * test/fixtures/mvp-haskell/ (ArithPrim.hs, CrossModCaller.hs, HigherOrder.hs, LazyPair.hs, TreeTransform.hs).  
     * test/Main.hs section headings: N. GHC Plugin & MVP Haskell Translation Tests (TP-INGOLSTADT-MVP-002) and P. Polyglot Linker Tests (TP-INGOLSTADT-MVP-004).  
     * witnesses/koka-v3\_2-perceus-delta.dhall lists Frankenstein.Funnel.MVP (mvpCoreShard, haskellMVPPlugin, c99MVPPlugin, rustMirMVPPlugin).  
     * Notably, there is **no formal "release criteria" or unified MVP definition document** found in frankenstein (source: 1923).  
   * **What already works today (strong foundation) (source: 36, source: 1920, source: 1922, source: 1924):**  
     * **Self-hosting bootstrap fixpoint:** Stage 2 \== Stage 3 byte-identical MLIR across all self-hosted modules (tools/self-host-shake/Main.hs).  
     * **Test suite:** 36 test groups in test/Main.hs; test-hellos.sh **21/21 pass (0 fail)** across Koka, Python, Haskell, Rust, Mercury; test-surd-mercury.sh (9 targets) byte-identical to native Mercury; test-surd-idris2.sh (4 targets) byte-identical with KK\_RECYCLE=1 (though surd-quintic takes \~7 min vs \<1s native Idris2); test/frozen/GP001/run.sh (12 adversarial tests across 3 groups: parity vs ghc \-O2, 3-TU separate compilation, 5 negative must-fail PMWA/Profile-0 tests).  
     * **Core pipelines & backends:** MLIR emitter (native \+ wasm32), freestanding C11 backend for UringDriver (organ\_uring\_bridge.h, ORGAN\_PROFILE\_FREESTANDING\_LINEAR / ORGAN\_PROFILE\_THREAD\_LOCAL\_PERCEUS, probeUringKernelSupport), Bacon-Rajan cycle collector kk\_cycle.c (5 tests), .organ-iface boundary checks (arity, evidence, profile, negative PMWA checks), LiquidProfile Z3 QF\_LIA checks, SynquidHole, KOracle (4 QuickCheck props), BridgeBisim (8 groups), Plotkin evidence mode (--evidence=plotkin, abort handlers via setjmp/longjmp).  
     * **End-to-end languages working on basic/hello/some real workloads:** Koka, Python, Haskell (single-file), Rust (non-recursive), Mercury (byte-identical demos), Idris2 (byte-identical with KK\_RECYCLE=1), Go (arith), Futhark (arith).  
   * **What is broken, partial, or missing right now (source: 36, source: 1920, source: 1921, source: 1922, source: 5):**  
     * **Perceus / memory-safety bugs (Phase 12c):** FRANKENSTEIN\_NEW\_PERCEUS=1 (ConsumingUses) exists behind a gate, auditing over-counting vs legacy heuristic; known over-drop / spurious-drop bugs in nested list comprehensions (Linker.hs, Liveness.hs, Perceus.hs), complex non-EVar ECase scrutinees under KK\_RECYCLE=1, and recursive call sites (PromoteRecursiveLambdas.hs show\_derived printing freelist-sentinel garbage under KK\_RECYCLE=1).  
     * **Self-hosted binary workarounds (NormalizePatterns.hs):** String comparison bugs in the self-hosted binary (isBoolConCase) and a single-element-list code path bug in emitConChain currently patched over with integer literal normalization and forced PatWild defaults.  
     * **C / C++ / Rust gaps (critical for Sectile per CHARTER.md, source: 5):**  
       * CHARTER.md explicitly states: *"Sectile remains paused until Ingolstadt can ingest C/C++/Rust and drive verification checks for telix and pgcl."*  
       * Rust bridge: does **not** yet translate recursive MIR calls (emits mir\_term stubs; recursive Rust like factorial.rs omitted from BridgeBisim.hs).  
       * C++: registered as a driver (cpp) in buildRoster15Registry, **no dedicated translation logic** specified.  
       * C / C11: has a driver manifest (c11) and emits C11 glue/headers (UringDriver, Python C-API), no full production C ingestion noted here.  
     * **Multi-module & stdlib blockers:**  
       * Haskell: test-surd-haskell.sh fails ("Could not find module Surd.\*") because the GHC bridge runs a single .hs file and cannot resolve cross-module imports / package DBs (also GHC 9.15 vs Surd compat).  
       * Koka: test-surd-koka.sh segfaults on unresolved stdlib symbols (sin, pow, max) calling NULL stubs.  
       * String ABI gaps (Phase 9): Native string output only works from Koka and Python (and tested in hello suite for Haskell/Rust/Mercury, though Phase 9 notes other bridges degrade to integer length output).  
     * **Mercury / Scheme bisimulation gaps:** Mercury bridge doesn't resolve HLDS unification vars into arithmetic builtins yet (krun \== mmc pending); Scheme CPS-converts but K oracle can't model higher-order continuations.  
     * **OrganIR gaps (Consumer.hs):** TODO: Revisit EReuse; several constructs (ETuple, EList, ERaise, EUnreachable, TAny, TSyn type args) are lowered via placeholders/defaults; GIMPLE backend mentioned in nadiverse-vision (source: 5\) is **not implemented** (source: 36).  
     * **ADR-0001 (polytropos migration):** Expr is partitioned into 4 strata in Frankenstein.Core.Types, ready for mechanical post-Q03.1 migration to polytropos open ADTs (TP-FRANK-Q03-007..010), not yet migrated (source: 5, source: 36, source: 1922).  
     * **Wasm validation (Phase 5b):** Currently uses Node.js; KWasm verification loop is a future item (source: 1921, source: 1923).  
> 3. **Structure the Response Clearly:**  
   * **Direct Answer / Framing:** Point out that frankenstein has **no single written release criteria / MVP definition**, and its own code points to a smaller MVP (haskellMVPPlugin, c99MVPPlugin, rustMirMVPPlugin, TP-INGOLSTADT-MVP-002/004) than the full 15-driver vision. So "what is needed" depends on *which* MVP you actually mean.  
   * **Three Concrete Definitions of MVP (from smallest to Nadiverse-critical-path):**  
     1. **MVP 1: The "Ingolstadt Funnel" Core MVP** (already \~85% done — aligns with Frankenstein.Funnel.MVP & TP-INGOLSTADT-MVP-002/004): Reliable polyglot compilation & linking of Haskell, Rust, and C (plus Koka) into OrganIR → MLIR/C11 with sound Perceus RC and .organ-iface checks.  
     2. **MVP 2: The "Sectile-Unblocking" MVP** (matches CHARTER.md's explicit gate: *"ingest C/C++/Rust and drive verification checks for telix and pgcl"*).  
     3. **MVP 3: The "Real-World Multi-Module Compiler" MVP** (running multi-module libraries like Surd cleanly across bridges without segfaults or 7-minute runtimes).  
   * **Exact Checklist of What Is Needed for Each Tier** (using concrete items from the repo: Phase 12c Perceus bugs, NormalizePatterns self-host bugs, Rust recursive MIR calls, C++ translation logic, .organ-iface/OrganIR EReuse & gaps, test-surd-haskell.sh, test-surd-koka.sh, ADR-0001 polytropos migration, GIMPLE doc-vs-code drift).  
   * **What You Can Explicitly Defer (Not Needed for MVP):** KWasm loop, full Scheme/Mercury K-oracle bisimulation, GIMPLE backend (since MLIR \+ C11 already work), Surd-Idris2 speed parity, and all 15+ niche drivers.  
   * **Bottom Line / Recommended Target:** Anchor the MVP on **MVP 2 (clean Haskell/Koka/Rust/C \+ C++ ingestion \+ sound Perceus \+ .organ-iface boundaries \+ no self-host bugs)** because CHARTER.md says Sectile is paused waiting for exactly that.  
> 4. **Check Formatting & Guidelines:**  
   * Plain markdown prose, NO \<report\> tag.  
   * Strict \[cite: source\_id\] citations (outside code blocks).  
   * LaTeX only if mathematical notation is used (not really needed here).  
   * Single spaces around table pipes \|.  
   * No internal meta-language ("snippets", "research material").

Let's write a crisp, practical, grounded answer.There is no formal MVP or release-criteria document in frankenstein yet1, and the existing codebase hints at a much tighter MVP scope than the full Nadiverse vision—specifically Frankenstein.Funnel.MVP (mvpCoreShard, haskellMVPPlugin, c99MVPPlugin, rustMirMVPPlugin), the test/fixtures/mvp-haskell/ suite, and test/Main.hs milestones TP-INGOLSTADT-MVP-002 (GHC Plugin & MVP Haskell) and TP-INGOLSTADT-MVP-004 (Polyglot Linker)1.  
Because of that, what is needed depends on which **definition of MVP** you adopt. You already have a surprisingly strong baseline: byte-identical self-hosting across Stages 2 and 3, 21/21 passing hello-world suites across five languages, byte-identical Mercury and Idris2 Surd demos (with KK\_RECYCLE=1), 36 test groups in test/Main.hs, working .organ-iface / PMWA boundary checks, a Bacon-Rajan cycle collector (kk\_cycle.c), and a freestanding C11 UringDriver backend1.  
Here is what is still missing, broken down across three concrete MVP tiers:

### **1\. MVP Option A: The "Funnel" MVP (Fix Correctness in What Already Exists)**

Matches Frankenstein.Funnel.MVP and TP-INGOLSTADT-MVP-002/004: reliably compile, link, and check small-to-medium Haskell, Rust, Koka, and C modules with sound memory management1.  
To make this tier genuinely rock-solid rather than demo-grade, you need to close **four correctness bugs**:

> * **Finish Phase 12c Perceus cleanup (FRANKENSTEIN\_NEW\_PERCEUS=1):** Resolve the over-drop and spurious-drop bugs currently worked around in Linker.hs, Liveness.hs, Perceus.hs (nested list comprehensions and complex non-EVar ECase scrutinees under KK\_RECYCLE=1), and PromoteRecursiveLambdas.hs (where show\_derived prints freelist-sentinel garbage under KK\_RECYCLE=1), and switch analyzeUsage over from the legacy heuristic to Perceus-faithful ConsumingUses by default1.  
> * **Fix the two self-hosted binary bugs behind NormalizePatterns.hs:** Remove the need to paper over broken string comparisons (isBoolConCase) and the single-element-list code path bug in emitConChain1.  
> * **Complete Rust recursive MIR translation:** Right now the Rust bridge emits mir\_term stubs for recursive calls, forcing recursive Rust tests like factorial.rs out of BridgeBisim.hs1.  
> * **Resolve OrganIR consumer placeholders (Consumer.hs):** Clarify and implement EReuse semantics (currently passing the same EVar for both alloc and body as a placeholder) and tighten placeholders for ETuple, EList, ERaise, EUnreachable, TAny, and TSyn type arguments1.

### **2\. MVP Option B: The "Sectile-Unblocking" MVP *(Recommended Target)***

Matches your CHARTER.md gate directly: **“Sectile remains paused until Ingolstadt can ingest C/C++/Rust and drive verification checks for telix and pgcl.”**2  
This requires **everything in Option A**, plus:

> * **Real C and C++ translation logic:** Today c11 exists mainly as a driver manifest and C11 glue emitter (UringDriver, external headers, Python C-API wrappers), and cpp is registered in buildRoster15Registry without dedicated translation logic1. Both need real structured ingestion so pgcl (C) and C++ targets can actually lower into OrganIR.  
> * **Complete ADR-0001 (polytropos migration for OrganIR):** Frankenstein.Core.Types is already partitioned into 4 strata for mechanical migration, and CHARTER.md lists finishing this transition (TP-FRANK-Q03-007..010) as Ingolstadt’s next arc1.  
> * **Verification bridge ready for tessera / telix:** Upgrade emitRocqSpecSkeleton (currently generating basic ZArith tags and type parameters1) only enough to emit real verification obligations against tessera, alongside the existing LiquidProfile Z3 checks and .organ-iface Profile-0 linearity checks1.  
> * **Align docs with reality:** Either remove GIMPLE from nadiverse-vision (ARCHITECTURE.md / CHARTER.md)2 or explicitly mark it post-MVP, since frankenstein currently has no GIMPLE backend and already targets MLIR and C111.

### **3\. MVP Option C: The "Multi-Module Library" MVP**

*Can compile real multi-module user libraries (like Surd) end to end across the major bridges without crashing.*  
This requires **Option A** (and ideally Option B), plus closing the active regression-script blockers:

> * **Multi-module Haskell support (test-surd-haskell.sh):** Teach the GHC bridge to accept a full source tree or a GHC package DB pointing to dist-newstyle, instead of failing with "Could not find module Surd.\*" on single .hs invocations (plus resolving GHC 9.15 package compatibility)1.  
> * **Koka runtime shim coverage (test-surd-koka.sh):** Add missing runtime shims for standard math/utility symbols (sin, pow, max, etc.) so compiled Koka Surd demos stop segfaulting on NULL stubs1.  
> * **String-ABI parity (Phase 9):** Finish native string output across bridges that still degrade to printing integer string lengths1.

### **What You Can Explicitly Defer Beyond MVP**

To keep frankenstein from blocking the rest of the Nadiverse, none of the following belong in an MVP:

| Item | Why It Can Wait |
| :---- | :---- |
| **GIMPLE backend**1 | MLIR and freestanding C11 already cover native and wasm32 targets1. |
| **KWasm verification loop (Phase 5b)**1 | Node.js execution already validates Wasm emission1. |
| **Mercury arithmetic & Scheme K-oracle bisimulation**1 | Structural checks pass; Mercury demos are already byte-identical to native mmc1. |
| **Surd-Idris2 performance parity**1 | surd-quintic is correct/byte-identical with KK\_RECYCLE=1, just slow (\~7 min vs. \<1 s) due to Perceus boxing1. |
| **Full coverage of all 15+ drivers**1 | Keep secondary languages (Go, Futhark, Swift, OCaml, Erlang, F\#) as experimental until Haskell, Rust, Koka, and C/C++ pass cleanly. |

**Bottom line:** If your goal is a pragmatic MVP that actually unlocks the rest of the Nadiverse, define it as **Option B**: sound Perceus (FRANKENSTEIN\_NEW\_PERCEUS=1 default, zero KK\_RECYCLE=1 over-drops), clean self-hosting without NormalizePatterns workarounds, working recursive Rust MIR translation, real C/C++ ingestion, and ADR-0001 complete on OrganIR. That gives you a crisp, verifiable exit gate to unpause telix and pgcl2.

#### **Referenzen**

> 1.   
> 2. nadiverse-vision-latest.md