# The Nadiverse

**Building and formally verifying scalable operating-system kernels—and the multilingual compiler and structured synthesis toolchain required to pull it off.**

The Nadiverse is the software ecosystem of Nadia Chambers, organized into four constellations atop a layer of standalone Haskell foundation libraries. Everything in the active stack serves one closed engineering loop:

> **Cellarius** (interactive environment, code database, and verified synthesis orchestrator) drives **Ingolstadt** (a massively multilingual compiler and transformation toolchain) in order to build, retrofit, and formally verify **Sectile** (virtual-memory algorithms, a clean-slate microkernel, and a Rocq machine model).

**Mirrors:** [GitHub](https://github.com/NadiaYvette/nadiverse-vision) · [GitCode](https://gitcode.com/NadiaYvette/nadiverse-vision) · [Disroot](https://git.disroot.org/NadiaYvette/nadiverse-vision) · [Framagit](https://framagit.org/NadiaYvette/nadiverse-vision) · [Radicle Web](https://radicle.network/nodes/iris.radicle.network/rad:zqykaqjnoA8a1harMdQVsigC7VwH)

---

## Why This Exists (and Why You Don't Have to Buy All of It)

Modern systems software is running into four compounding walls:
1. **Virtual memory & kernel security:** Physical RAM has outgrown 4 KiB paging, while autonomous AI vulnerability discovery has turned formal kernel verification from academic polish into baseline survival.
2. **Language silos in systems code:** Real kernels are already multilingual—spanning multiple assembly ISAs, systems languages, and theorem-prover specifications—yet toolchains still treat cross-language interop and verification as brittle glue.
3. **The verification labor bottleneck:** Verified kernels and multilingual compilers require more code than ad-hoc editing can sustain, while unstructured LLM coding agents trade away rigor for speed.
4. **Text as an afterthought:** Internationalization, localization, and accessibility are routinely bolted on too late to shape software architecture.

Although these four tiers fit together as one vertical stack, **the pieces are built to pay rent independently**. Eight packages across Shared Foundations and Cellarius (`gongju`, `polytropos`, `penelope`, `pykinos`, `cek`, `smirk`, `gargamelle`, `gachi`) are standalone Hackage libraries usable today, `tessera` is a reusable Rocq machine model, and `pgcl` brings superpaging retrofits directly to existing kernels (Linux, FreeBSD, illumos, Zircon, seL4).

---

## Architectural Overview

```text
┌────────────────────────────────────────────────────────────────────────┐
│ TIER 4 · CELLARIUS  (Structured, Verifiable Coding in the Large)       │
│   ├── sarutahiko   Coding REPL / IDE                                   │
│   ├── yamaarashi   Category- and type-directed synthesis orchestrator  │
│   ├── hashigakari  Structured code-in-database store                   │
│   ├── gargamelle   Institutions, virtual equipments & verification     │
│   ├── utai         Model / neural-network gateway                      │
│   ├── kogaki       Wire protocols, codecs, and CLI i18n                │
│   ├── kagami-ita   Telemetry and observability                         │
│   └── gachi        Multi-language repo scaffolding & hygiene           │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 3 · INDRAPRASTHA  (Typed Text, i18n/l10n & Accessibility — Paused)│
│   └── vyasa        Typed localization/i18n/a11y, structural editor,    │
│                    and GUI/CLI input methods                           │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 2 · INGOLSTADT  (Massively Multilingual Compilation)              │
│   ├── frankenstein Unified multilingual compiler (OrganIR -> MLIR/GCC) │
│   ├── organ-bank   Language front-ends and driver ecosystem            │
│   └── tooling      Derived LSP services & kernel verification bridges  │
├────────────────────────────────────────────────────────────────────────┤
│ TIER 0–1 · SECTILE  (North Star: Memory Scale & Verified Kernels)      │
│   ├── tessera      Formal machine model in Rocq                        │
│   ├── telix        Clean-slate microkernel for page-clustered VM       │
│   ├── pgcl         Superpaging retrofits (Linux/BSD/illumos/Zircon/seL4│
│   └── RISC-V MMU   Exploratory hardware extensions (QEMU / FPGA)       │
├════════════════════════════════════════════════════════════════════════┤
│ SHARED FOUNDATIONS  (Standalone Haskell Libraries, Live on Hackage)    │
│   gongju · polytropos · penelope · pykinos · cek · smirk               │
└────────────────────────────────────────────────────────────────────────┘