# Charter: What the Nadiverse Is, and Why Build It

The Nadiverse is a clean-slate, multi-layer systems research and engineering effort in the tradition of Niklaus Wirth's Project Oberon. Rather than layering incremental patches onto decades-old compromises, it pairs underused architectural ideas with modern formal methods, type theory, and systems algorithms across four fundamental layers of computing: operating-system kernels, compilers, structured code synthesis, and textual communication.

---

## Overarching Thesis: Four Axes of Scale

Every constellation in the Nadiverse attacks a distinct bottleneck of **scale**:

| Constellation | Axis of Scale | Core Question |
| :--- | :--- | :--- |
| **Sectile** *(North Star)* | **Memory** | How do we scale virtual memory and verify kernel invariants when RAM grows exponentially faster than TLBs and exploits are synthesized at machine speed? |
| **Ingolstadt** | **Programming languages** | How do we compile, interoperate, and formally analyze dozens of languages—from assembly to theorem provers—without brittle glue or compiler monocultures? |
| **Cellarius** | **Amount of code** | How do we build and maintain verified, multi-million-line systems stacks without sacrificing mathematical rigor to unstructured code generation? |
| **Indraprastha** *(Paused)* | **Natural languages** | How do we make internationalization, localization, and accessibility first-class, statically typed concerns instead of brittle string tables? |

Sectile is the north star of the entire effort: every active constellation exists transitively to make Sectile possible, not the other way around.

---

## Why Build All of These Layers? (The 0th → 3rd Order Escalation)

An obvious question for any outside reader is why one project spans a kernel, a multilingual compiler, and an autonomous coding environment. None of the upper layers were invented for their own sake; each was forced into existence by the engineering bottlenecks of the layer beneath it.

1. **0th-order problem (`pgcl`):** The work began with a concrete operating-system bottleneck—page-clustered superpaging algorithms for large-memory virtual memory—and an effort to retrofit them into existing kernels, initially using bounded model checkers such as CBMC to track down subtle invariants across large codebases.
2. **1st-order escalation (`telix` and `tessera`):** Retrofitting invasive virtual-memory designs into legacy monolithic kernels encounters steep architectural and upstream inertia. That made a clean-slate microkernel (`telix`) necessary as an unencumbered arena where those VM and systems ideas are first-class citizens. At the same time, the post-Mythos security environment—where frontier AI models autonomously uncover decades-old memory bugs and synthesize multi-step kernel exploits—turned formal verification (`tessera`) from academic luxury into baseline necessity.
3. **2nd-order escalation (Ingolstadt):** Serious verified kernel engineering is inherently multilingual. Even before writing OS subsystems in safer high-level languages (in the lineage of Microsoft Research's Singularity and Midori), a kernel already spans multiple assembly ISAs and low-level systems languages; formally verifying it adds theorem-prover and specification languages to the mix. Rather than gluing compilers, parsers, and proof assistants together with fragile scripts, Ingolstadt revives the interactive, multi-language spirit of POPLOG on modern foundations—lowering many front-ends into a shared intermediate representation (`OrganIR`) and modeling program analysis, transformation, and synthesis compositionally via algebraic effects.
4. **3rd-order escalation (Cellarius):** Designing, transforming, and verifying code across both Sectile and Ingolstadt exceeds what manual file-by-file editing can sustain, yet generic LLM coding agents lack structural awareness and proof discipline. Cellarius provides the structured code database (`hashigakari`), formal specification kernel (`gargamelle`), and orchestrated transformation engine (`yamaarashi` / `sarutahiko`) needed to operate Ingolstadt reliably at scale.

Read top-down, the operational loop is simple: **Cellarius drives Ingolstadt to build and verify Sectile.**

---

## The Constellations

### Sectile: Page-Clustered Superpaging & Verified Kernels

Modern machines have outgrown 4 KiB pages, causing severe TLB misses on large working sets, yet conventional superpaging forces an uneasy trade-off between internal fragmentation, compaction stalls, and unpredictable fallback to base pages. On architectures offering a dense spectrum of page sizes, **page clustering** restructures physical allocation to shift the distribution of superpage translations from a fragile geometric distribution to a negative-binomial distribution with its mode at the kernel allocation unit—making large-memory translation both predictable and space-efficient.

Sectile pursues this goal across three complementary tracks:

* **`tessera`:** A formal machine model in Rocq that grounds kernel specifications and verification proofs.
* **`telix`:** A clean-slate microkernel/framekernel serving as a first-class vehicle for page-clustered superpaging alongside modern kernel architecture:
  * sublinear reserved memory footprint and pervasive range/extent-based memory management,
  * pervasive asynchrony with an efficient SQ/CQ asynchronous native syscall interface,
  * network-structured control plane, gang scheduling, and clustering,
  * Singularity/Midori-style support for memory-safe, higher-level languages inside the kernel.
* **`pgcl`:** A campaign to retrofit page-clustered superpaging onto existing production and research kernels—targeting Linux, FreeBSD, illumos, Zircon, and seL4—paired with exploratory RISC-V MMU extensions evaluated via QEMU and FPGA prototypes.

---

### Ingolstadt: Massively Multilingual Compilation

Inspired by POPLOG's unified multi-language environment and motivated by both Singularity/Midori-style safe kernel components and cross-language verification, Ingolstadt breaks the assumption that each programming language must live inside its own isolated compiler silo.

* **`frankenstein` & `organ-bank`:** A unified compiler and front-end ecosystem lowering diverse languages into a common intermediate representation (`OrganIR`) and targeting C11, MLIR, and GIMPLE.
* **Explicit memory profiles for kernel viability:** `OrganIR` tracks memory management explicitly (`freestanding_linear`, Perceus `refcounted_rc`, and `managed_gc`) so high-level safe languages can target freestanding kernel contexts without hidden runtime assumptions.
* **Compositional semantics & tooling:** Modeling compiler passes and program semantics with algebraic effects (`penelope`) and row-polymorphic open ADTs (`polytropos`) lets Ingolstadt share infrastructure across seamless cross-language FFI, compiler-monoculture alternatives, documentation/style auditing, derived LSP services, and verification bridges into `tessera` and `sarutahiko`.

---

### Cellarius: Structured, Autonomous Programming in the Large

Mainstream AI coding tools treat software as raw text streams edited via fragile diffs, making them poorly suited for compilers, kernels, and formally verified code. Cellarius approaches autonomous engineering as a **type-directed, structure-preserving discipline**:

* **Code as structured data:** `hashigakari` stores codebases as queryable, indexed semantic structures rather than flat text files, surfaced through the `sarutahiko` interactive REPL/IDE.
* **Categorical orchestration:** `yamaarashi` exposes type- and category-directed program transformations as composable operations, ascending from individual functions and modules up to packages and entire constellations.
* **Anti-Gettier verification:** `gargamelle` represents specifications and cross-language boundaries via Goguen–Burstall institutions, virtual equipments, and sheaf cohomology. Crucially, probabilistic neural proposals (`utai`) are strictly firewalled from deductive verification witnesses—a lucky guess is never mistaken for a proof.
* **Operational hygiene:** `gachi`, `kogaki`, and `kagami-ita` provide uniform multi-language repo scaffolding, wire codecs/CLI internationalization, and telemetry across the suite.

---

### Indraprastha: Typed Textual Communication *(Paused)*

Internationalization, localization, globalization, and accessibility (`i18n`/`l10n`/`g11n`/`a11y`) are almost universally treated as late-stage string tables, preventing human-language realities—complex morphology, bidirectional and vertical scripts, non-Latin input methods, and Braille displays—from shaping core interfaces.

Indraprastha (`vyasa` and companion libraries) applies advanced static type systems to localization frameworks (such as Fluent), structural editing, input methods, accessibility hardware, and industry-standard machine-translation workflows. Every other constellation eventually depends on textual output and input; Indraprastha is paused solely to concentrate current engineering bandwidth on Cellarius.

---

### Shared Foundations

Underlying Ingolstadt and Cellarius is a layer of standalone, general-purpose Haskell libraries published on Hackage (`gongju`, `polytropos`, `penelope`, `pykinos`, `cek`, `smirk`). Although several—such as `smirk` (parsing/regex), `cek` (abstract machines), and `gongju-dissect` (McBride dissection)—arise naturally from language processing, all six are maintained as clean, reusable foundations useful well outside the Nadiverse.

---

## Engineering Principles and Non-Goals

* **First-principles clean-room design:** Favor coherent, minimal architectures in the Wirth/Oberon tradition over patching legacy compromises.
* **Formal models as load-bearing structure:** Types, algebraic effects, institutions, and machine models (`tessera`, `gargamelle`, `polytropos`, `penelope`) are part of the construction machinery, not documentation bolted on afterward.
* **Standalone utility at every layer:** Foundation libraries and intermediate components must stand on their own, build cleanly in isolation, and deliver value without requiring adoption of the whole stack.
* **Local-first, forge-independent sovereignty:** Every package builds in cleanroom sandboxes without ambient environment state, repositories are mirrored across multiple independent forges, and execution pipelines respect strict local/budget firewalls rather than single-vendor lock-in.
* **Explicit Non-Goals & Scope Boundaries:**
  * *Custom silicon / tape-outs:* Out of scope unless dedicated hardware resources materialize; hardware exploration stays bounded to QEMU patches and, where feasible, FPGA soft-cores.
  * *Unverified "vibe coding":* Neural models propose and search, but never bypass static types, cleanroom builds, or formal witness checks.
  * *Parallelizing everything at once:* **Indraprastha** remains paused until Cellarius raises coding throughput; **Sectile** remains paused until Ingolstadt can ingest C/C++/Rust and drive verification checks for `telix` and `pgcl`.

---

## Current Horizon and Active Arcs

* **Cellarius *(Primary Active Focus)*:** Lifting throughput bottlenecks in `yamaarashi` by exposing a richer repertoire of categorical operations as MCP tool capabilities, adding dependency-scoped library indexing, bounded prompts, and automatic task-packet subdivision, and extending orchestration from single modules to packages and suites.
* **Ingolstadt *(Next Up)*:** Completing the transition of `OrganIR` tree decoration to `polytropos` row-polymorphic open ADTs (see [`ADR-0001`](adr/0001-polytropos-open-adts-over-ttg.md)) and unifying language front-ends (`organ-bank`) into a single cohesive compiler pipeline.
* **Sectile *(Paused Awaiting Ingolstadt + Hardware)*:** `tessera`'s standalone Rocq machine model is complete and awaiting real verification targets to exercise it; `telix`'s second prototype and `pgcl`'s kernel retrofits are staged to resume once `frankenstein` can ingest C, C++, and Rust alongside adequate test hardware.
* **Indraprastha *(Paused)*:** Initial `vyasa` repository created; active work deferred until Cellarius throughput unblocks it.
