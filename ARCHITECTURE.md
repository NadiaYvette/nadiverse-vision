# A Map of the Nadiverse

## Dependencies and Layers, with Diagram

                       ┌─────────────────────────────────────────────────────┐
                       │ TIER 4 · CELLARIUS  (Autonomous Coding in the Large)│
                       │  sarutahiko (REPL/IDE) · yamaarashi (orchestrator)  │
                       │  hashigakari (code DB) · utai (model gateway)       │
                       │  gachi (scaffolding)   · gargamelle (institutions)  │
                       │  kogaki (wire/i18n)    · kagami-ita (telemetry)     │
                       └──────────┬──────────────────────────┬───────────────┘
                                  │                          │
                 uses LSP / IR    │                          │ builds & verifies
                (eventually)      ▼                          │ code across all tiers
   ┌──────────────────────────────────────────┐   ┌──────────┴──────────────────────┐
   │ TIER 3 · INDRAPRASTHA  (Paused)          │   │ TIER 2 · INGOLSTADT             │
   │  vyasa (typed l10n/i18n/a11y, editor,    │   │  frankenstein (multilingual     │
   │         input methods)                   │   │    compiler, OrganIR -> MLIR /  │
   └────────────────────┬─────────────────────┘   │    GIMPLE) · organ-bank         │
                        │                         └──────────────┬──────────────────┘
                        │                                        │ compiles & checks
                        │                                        ▼
                        │                         ┌─────────────────────────────────┐
                        │                         │ TIER 0–1 · SECTILE (North Star) │
                        │                         │  telix (de novo kernel)         │
                        │                         │  pgcl  (Linux/BSD/illumos/      │
                        │                         │         Zircon/seL4 retrofits)  │
                        │                         │  tessera (Rocq machine model)   │
                        │                         │  RISC-V MMU ext. (QEMU / FPGA)  │
                        │                         └─────────────────────────────────┘
                        │
     ═══════════════════╧═══════════════════════════════════════════════════════════
     SHARED FOUNDATIONS (Haskell libraries consumed across Tiers 2–4)
       gongju (type-level combinators)    · polytropos (O(1) SmallArray# open ADTs)
       penelope ((m,n,k,r)-ary effects)   · pykinos (cache/SIMD blocked structures)
       cek (generic CEK/CESK machine)     · smirk (effectful regex/globbing)
     ═══════════════════════════════════════════════════════════════════════════════

## Key Cross-Cutting Invariants

## Repository and Package Map

## Index of Cross-Repo ADRs
