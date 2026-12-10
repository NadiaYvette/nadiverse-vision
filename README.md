# The Vision of the Nadiverse

This repository is for the documentation of the vision pursued by the Nadiverse, meaning the software universe of Nadia Chambers.

**Mirrors:** [GitHub](https://github.com/NadiaYvette/nadiverse-vision) · [GitCode](https://gitcode.com/NadiaYvette/nadiverse-vision) · [Disroot](https://git.disroot.org/NadiaYvette/nadiverse-vision) · [Framagit](https://framagit.org/NadiaYvette/nadiverse-vision) · [Radicle Web](https://radicle.network/nodes/iris.radicle.network/rad:zqykaqjnoA8a1harMdQVsigC7VwH)

1. `CHARTER.md` describes
  - constellations, motivations and content of the constituent constellations
  - engineering principles and explicit non-goals
  - the current horizon and active arcs being pursued
2. `ARCHITECTURE.md` describes or provides
  - dependencies and layers of Nadiverse constellations, with diagrams
  - key cross-cutting invariants
  - the repositories and packages, with maps
  - an index of cross-repo ADRs (Architecture Decision Records)

---

## The Name

The Nadiverse takes its name from its principal author, Nadia Chambers. It analogises the collection of software with a universe, which in turn fits with its notion of constellations for its high-level subdivisions.

---

## Motivation & Architecture: Concepts in Plain English

The Nadiverse is wide-ranging, spanning the kernel, compiler, textual communication, and programming itself on scales and scopes aspiring to Niklaus Wirth's Oberon Project.

1. Sectile: the kernel
  - page clustered superpaging for Telix with retrofits intended for
    * Linux
    * FreeBSD
    * illumos
    * Zircon
    * seL4
  - formal methods and verification
  - Telix flagship kernel additionally featuring
    * sublinear reserved memory footprint
    * network-structured control plane
    * pervasive asynchrony
    * pervasive range/extent-based memory management
    * gang scheduling
    * clustering
    * efficient SQ/CQ asynchronous native syscall interface
    * Singularity/Midori-style low-level language support
2. Ingolstadt: the compiler
  - large-scale multilingualism
    * seamless FFI between numerous languages
    * compiling languages now suffering from compiler monocultures
  - modelling semantics with algebraic effects
  - category-theoretic infrastructure for
    * documentation and comment auditing
    * coding style
    * program transformation
    * program synthesis
  - enabling Singularity/Midori strategies for Telix
3. Indraprastha: text display and input
  - leveraging advanced type systems for localisation and internationalisation frameworks
  - integration with input methods
  - extending coverage for accessibility e.g. Braille input and display
  - integrating with machine translation assistance according to the translation field's norms
  - enabling internationalisation, localisation, globalisation and accessibility Nadiverse-wide
4. Cellarius: programming
  - seeking "autonomous programming in the large"
  - driving type-directed program synthesis with neural networks
  - driving categorical program transformations with neural networks
  - using neural networks to assist type-directed program synthesis internals
  - AST-oriented editing tooling for neural networks' use
  - ascending levels of code bundling hierarchy for increasing scales of program synthesis
  - enabling the amount of programming required for the Nadiverse

Quite a bit of this should likely go in `CHARTER.md` and `ARCHITECTURE.md`.

---

## Architectural Tier Map

Here, to interpret "NYC", note the author's, Nadia Yvette Chambers', initials. Tier 5 might be a bit of a reach on account of material and cost constraints.

```
┌────────────────────────────────────────────────────────────────────────┐
│ TIER 5 `nyc/ix` on `nyc64`: Aspiring to an Analogue of Project Oberon? │
│   ├── `nyc64`                (My Own CPU Architecture?)                │
│   ├── `NYCstation`           (My Own Workstation Model?)               │
│   ├── `NYCpad`               (My Own Laptop Model?)                    │
│   ├── `NYCserver`            (My Own Midrange System Model?)           │
│   └── `NYCiot`               (My Own IoT System Model?)                │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 4 Cellarius: `sarutahiko` et al for AI-Assisted Coding            │
│   ├── `sarutahiko`           (IDE/Coding REPL inspired by Hermes)      │
│   ├── `yamaarashi`           (Orchestrator inspired by `porcupine`)    │
│   ├── `hashigakari`          (Database for Code-in-Database IDE)       │
│   ├── `utai`                 (Neural Network SaaS Communication)       │
│   ├── `kagami-ita`           (Telemetry and Observability Library)     │
│   └── `kogaki`               (Protocol and Format Library)             │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 3 Indraprastha: `vyasa` et al for i18n/l10n/g11n/ally             │
│   ├── `vyasa` (names needed) (Localisation and Internationalisation)   │
│   ├── `vyasa`                (`vi` Analogue with i18n/l10n/g11n/a11y)  │
│   ├── `vyasa`                (Input Methods for GUI and CLI)           │
│   ├── `vyasa`                (RuntimeModel, ObsMor, Free VerifierAST)  │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 2 Ingolstadt: `frankenstein` et al for Compilation                │
│   ├── `frankenstein`         (Massively Multilingual Compiler System)  │
│   ├── `organ-bank`           (Multilingual Language Support Library)   │
│   ├── derived LSP tooling    (Integration Interface for IDEs and NNs)  │
│   └── verification tooling   (`pgcl` Virtual Memory & Telix broadly)   │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 0 & 1 Sectile: Telix, `pgcl` and RISC-V MMU Extensions for Kernel │
│   ├── Telix                  (Broad Kernel Design; Virtual Memory Idea)│
│   ├── `pgcl`                 (Retrofit Telix Virtual Memory to Kernels)│
│   └── RISC-V MMU Extensions  (Showcasing Telix' Virtual Memory)        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## The 4 Constellation Suite

| Tier | Constellation | Synopsis | Key Repertoire |
| :--- | :--- | :--- | :--- |
| **Tier 0** | RISC-V MMU Extensions | Dense Page Size Spectrum | `0x14` for SLBs like IBM POWER and `0x15` for every power of 2 translation size |
| **Tier 1** | Sectile | Page Clustered Superpaging | Tessera system model for verification, `pgcl` retrofitting existing kernels and Telix building a full kernel atop it |
| **Tier 2** | Ingolstadt | Massively Multilingual Compiler System | POPLOG-like interoperability, plus programming language-related tooling for Sectile and Cellarius |
| **Tier 3** | Indraprastha | `i18n`/`l10n`/`g11n`/`a11y` Text Communication | `vyasa` for editing, and other heretofore unnamed components for input and display leveraging advanced type systems |
| **Tier 4** | Cellarius | AI-Assisted Coding REPL/IDE | `sarutahiko` for the REPL/IDE, `yamaarashi` for orchestration, `hashigakari` for code-in-database, `kagami-ita` for telemetry and observability, `utai` for communication with neural network SaaS, `kogaki` for codecs and formats, `gargamelle` for the category-theoretic modelling of programs |

---

## Documentation Index

- [`CHARTER.md`](CHARTER.md) — Overarching thesis, constellations, engineering principles & non-goals, and current horizon & active arcs.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — Dependencies and layers with diagrams, key cross-cutting invariants, repository & package map, and index of cross-repo ADRs.
- [`docs/INDEX.md`](docs/INDEX.md) — Corpus inventory and reading maps -- to replace with ADRs?

---

## License

Licensed under the **Creative Commons Attribution Share Alike 4.0 International
 (CC-BY-SA-4.0)**.  
See [`LICENSE`](LICENSE) for details.
