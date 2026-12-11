# ADR-0002: Keep Published `proarrow` with an Internal Virtual Equipment Kernel in `gargamelle`

- **Status:** Accepted
- **Date:** 2026-12-11
- **Scope:** Cellarius (`gargamelle-core`, `gargamelle-equational`), Hackage Release Hygiene

## Context
`gargamelle` originally vendored both `proarrow` and `proarrow-equipment` from the upstream
`sjoerdvisscher/proarrow` repository. While `proarrow` is published on Hackage,
`proarrow-equipment` is unpublished and owned upstream. Leaving `proarrow-equipment` in
`gargamelle-core.cabal` broke cleanroom Hackage co-installability checks across the
67-package Nadiverse suite.

An audit of `gargamelle` showed that all Haskell imports come from published `proarrow`
(`Proarrow.Core`, `Proarrow.Tools.DPO`, limits/colimits), while the virtual double category
and proarrow equipment machinery is already implemented directly in
`Gargamelle.Category.Equipment`.

## Decision
Drop the unused `proarrow-equipment` dependency from `gargamelle-core` (and build manifests),
retain published `proarrow` for core categories and adhesive DPO rewriting, and maintain the
virtual equipment layer inside `gargamelle-core`. Do **not** build a de novo replacement for
`proarrow` right now.

## Alternatives Considered
1. **Build a de novo category-theory stack immediately:** Eliminates all upstream CT
   dependencies, but pushes a multi-month foundational detour onto an already deep critical
   path (`frankenstein` -> `yamaarashi` -> Hackage release hygiene).
2. **Fork and publish `proarrow-equipment`:** Unnecessary maintenance burden for code
   `gargamelle` no longer imports.

## Consequences
- **Positive:** Unblocked clean 67-package Hackage co-installability immediately; keeps the
  `gargamelle` equipment kernel tailored to Goguen–Burstall institutions and witness grades.
- **Negative:** Retains an upstream dependency on `proarrow` (`0.2`/`0.4` API evolution).
- **Revisit If:** `proarrow`'s typeclass encoding begins obstructing unification across
  `gargamelle`, `penelope` (polycategories), and `gongju`, at which point a clean-room CT
  foundation can be chartered as its own dedicated arc.