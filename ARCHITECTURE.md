# A Map of the Nadiverse

## Dependencies and Layers, with Diagram

```text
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
```

## Key Cross-Cutting Invariants

- **Flat, predictable memory layouts:** `polytropos` backs hybrid nominal-structural extensible records and open variants with $O(1)$ `SmallArray#` indexing (avoiding recursive type-level lookup and linked-list records); `pykinos` uses cache-line and SIMD-aligned unboxed blocks (`ByteArray#` / `PrimArray`) for hot maps, sets, queues, and piece-ropes.
- **Polycategorical effects & explicit memory profiles:** `penelope` models $(m,n,k,r)$-ary algebraic effects with static analysis and lowering hooks; `OrganIR` enforces explicit memory-management profiles (`freestanding_linear`, `refcounted_rc` via Perceus, and `managed_gc`) so higher-level safe languages can target freestanding kernel contexts.
- **Institutions, equipments, and anti-Gettier verification:** `gargamelle` represents specifications and cross-language boundaries via Goguen–Burstall institutions, virtual proarrow equipments, and cellular sheaf cohomology ($H^1$). Probabilistic heuristics (routing, timeouts) are strictly firewalled from deductive witness grades.
- **Cleanroom builds & multi-forge sovereignty:** Every package builds standalone without ambient `.ghc.environment.*` files (`write-ghc-environment-files: never`) and is verified in bubblewrap cleanrooms before Hackage release. Repositories are mirrored across multiple independent forges.

## Repository and Package Map

| Layer | Repository / Component | Role | Status |
| :--- | :--- | :--- | :--- |
| **Shared Foundations** | `gongju` | Type-level functor-stack combinators & McBride dissection | Active (Hackage) |
| **Shared Foundations** | `polytropos` | $O(1)$ `SmallArray#` row-polymorphic open ADTs & GHC plugin | Active (Hackage) |
| **Shared Foundations** | `penelope` | $(m,n,k,r)$-ary algebraic effects, static analysis, MLIR/GIMPLE backends | Active (Hackage) |
| **Shared Foundations** | `pykinos` | Cache- and SIMD-aligned blocked data structures & piece-ropes | Active (Hackage) |
| **Shared Foundations** | `cek` | Generic Felleisen–Friedman CEK/CESK abstract machines | Active (Hackage) |
| **Shared Foundations** | `smirk` | Effectful regex, Leo-Earley/Marpa parsing, and globbing | Active (Hackage) |
| **Tier 0–1 · Sectile** | `tessera` | Formal machine model (Rocq) for kernel verification | Prototype complete; paused |
| **Tier 0–1 · Sectile** | `telix` | De novo microkernel/framekernel for page-clustered superpaging | Prototype; paused awaiting `frankenstein` |
| **Tier 0–1 · Sectile** | `pgcl` | Page-clustered superpaging retrofits (Linux, FreeBSD, illumos, Zircon, seL4) | Paused awaiting `frankenstein` + hardware |
| **Tier 2 · Ingolstadt** | `frankenstein` & `organ-bank` | Multilingual compiler (`OrganIR` $\to$ C11 / MLIR / GIMPLE) & driver ecosystem | Active (next after Cellarius unblock) |
| **Tier 3 · Indraprastha** | `vyasa` | Typed l10n/i18n/a11y, structural editor, and input methods | Paused awaiting Cellarius throughput |
| **Tier 4 · Cellarius** | `sarutahiko` | Coding REPL/IDE, `yamaarashi` orchestrator, `hashigakari` code DB, `utai`, `kogaki`, `kagami-ita` | Active (primary focus) |
| **Tier 4 · Cellarius** | `gargamelle` | Goguen–Burstall institutions, virtual equipments, sheaf cohomology, `.gpatch` | Active (Hackage) |
| **Tier 4 · Cellarius** | `gachi` | Multi-language repository scaffolding, hygiene schemas, and retrofit tooling | Active (Hackage) |

## How the Tiers Mesh in Practice

To see how a real engineering task crosses constellation boundaries, trace a single goal—**verifying a virtual-memory invariant spanning kernel assembly and high-level systems code**:

1. **Query & orchestrate (Cellarius):** Through `sarutahiko`, an engineer (or `yamaarashi`) queries `hashigakari` for the relevant page-table modules and dependencies, decomposing the change into bounded, typed task packets.
2. **Parse, lower & transform (Ingolstadt):** `organ-bank` ingests the kernel's source languages (e.g., C, Rust, or high-level safe kernel code plus target-ISA assembly) into `frankenstein`'s `OrganIR`, using `polytropos` open ADTs and `penelope` effect rows to attach memory-profile (`freestanding_linear`) and type metadata without duplicating AST definitions.
3. **Check & witness (Cellarius $\leftrightarrow$ Sectile):** `gargamelle` translates cross-language boundary obligations across institutions and exports verification conditions against `tessera`'s Rocq machine model. Neural proposals from `utai` may suggest candidate patches or proof tactics, but only machine-checked deductive witnesses pass.
4. **Emit & deploy (Ingolstadt $\to$ Sectile):** Verified `OrganIR` lowers via MLIR/GIMPLE/C11 into `telix` or a `pgcl` retrofit patchset, ready for cleanroom build and QEMU/FPGA testing.

## Index of Cross-Repo ADRs

See [`adr/INDEX.md`](adr/INDEX.md) for the full table of Architecture Decision Records.

- [`ADR-0001`](adr/0001-polytropos-open-adts-over-ttg.md) — Use `polytropos` Row-Polymorphic Open ADTs Instead of Trees That Grow for `OrganIR`
- [`ADR-0002`](adr/0002-explicit-equipment-kernel-atop-proarrow.md) — Keep Published `proarrow` with an Internal Virtual Equipment Kernel in `gargamelle`
