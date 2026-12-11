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

## Architectural Tier Map

```
┌────────────────────────────────────────────────────────────────────────┐
│ TIER 4 Cellarius: `sarutahiko` et al for AI-Assisted Coding            │
│   ├── `sarutahiko`           (IDE/Coding REPL inspired by Hermes)      │
│   ├── `yamaarashi`           (Orchestrator inspired by `porcupine`)    │
│   ├── `hashigakari`          (Database for Code-in-Database IDE)       │
│   ├── `utai`                 (Neural Network SaaS Communication)       │
│   ├── `kogaki`               (Protocol and Format Library)             │
│   ├── `kagami-ita`           (Telemetry and Observability Library)     │
│   ├── `gachi`                (Project Skeleton Creation & Update)      │
│   └── `gargamelle`           (Category Theory Library)                 │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 3 Indraprastha: `vyasa` et al for i18n/l10n/g11n/a11y             │
│   ├── `vyasa` (names needed) (Localisation and Internationalisation)   │
│   ├── `vyasa`                (`vi` Analogue with i18n/l10n/g11n/a11y)  │
│   └── `vyasa`                (Input Methods for GUI and CLI)           │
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

## The 4 Constellations

| Tier | Constellation | Synopsis | Key Repertoire |
| :--- | :--- | :--- | :--- |
| | Shared Foundations | general-purpose libraries  | `cek` for interpretation, `gongju` tools for functions and text, `polytropos` for row-polymorphic open ADTs, `penelope` for $(m,n,k,r)$-ary effects, `pykinos` for blocked/chunked data structures |
| **Tier 0-1** | Sectile | Page Clustered Superpaging | Tessera system model for verification, `pgcl` retrofitting existing kernels and Telix building a full kernel atop it, RISC-V MMU Extensions |
| **Tier 2** | Ingolstadt | Massively Multilingual Compiler System | POPLOG-like interoperability, plus programming language-related tooling for Sectile and Cellarius |
| **Tier 3** | Indraprastha | `i18n`/`l10n`/`g11n`/`a11y` Text Communication | `vyasa` for editing, and other heretofore unnamed components for input and display leveraging advanced type systems |
| **Tier 4** | Cellarius | AI-Assisted Coding REPL/IDE | `sarutahiko` for the REPL/IDE, `yamaarashi` for orchestration, `hashigakari` for code-in-database, `kagami-ita` for telemetry and observability, `utai` for communication with neural network SaaS, `kogaki` for codecs and formats, `gachi` for project skeleton creation and update, `gargamelle` for the category-theoretic modelling of programs |

---

## Documentation Index

- [`CHARTER.md`](CHARTER.md) — Overarching thesis, constellations, engineering principles & non-goals, and current horizon & active arcs.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — Dependencies and layers with diagrams, key cross-cutting invariants, repository & package map, and index of cross-repo ADRs.
- [`adr/INDEX.md`](adr/INDEX.md) — Corpus inventory and reading maps -- to replace with ADRs?

---

## License

Licensed under the **Creative Commons Attribution Share Alike 4.0 International
 (CC-BY-SA-4.0)**.  
See [`LICENSE`](LICENSE) for details.
