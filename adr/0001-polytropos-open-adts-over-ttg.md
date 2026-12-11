# ADR-0001: Use `polytropos` Row-Polymorphic Open ADTs Instead of Trees That Grow for `OrganIR`

- **Status:** Accepted (Implementation in progress: `frankenstein` `TP-FRANK-Q03-007..010`)
- **Date:** 2026-12-11
- **Scope:** Ingolstadt (`frankenstein`, `organ-bank`), Shared Foundations (`polytropos`)

## Context
`frankenstein`'s `OrganIR` must carry pass-specific annotations (source spans, inferred types,
effect rows, lowering metadata) across a growing set of front-ends and backends without
duplicating the AST datatype for every compiler phase.

In GHC Haskell, the standard pattern is *Trees That Grow* (TTG): parameterising every
constructor by a pass index `p` and an open type family `XCon p`. In practice, TTG imposes
heavy boilerplate (`ForallX` constraint synonyms, orphan-prone standalone deriving, awkward
pass-polymorphic traversals, and rigid constructor sets when adding language-specific nodes).
OCaml sidesteps much of this friction using structural polymorphic variants (Garrigue 2000),
allowing passes to add, narrow, or refine AST constructors and fields incrementally.

## Decision
Represent `OrganIR` extensions and decorations using `polytropos` hybrid nominal-structural
extensible records and open variants backed by $O(1)$ `SmallArray#` indexing, rather than
stock TTG type families.

## Alternatives Considered
1. **Stock Trees That Grow (GHC-style):** Zero extra library dependencies, well-known in the
   Haskell community, but high constraint-plumbing tax and poor ergonomics for open constructor
   extension across many front-ends.
2. **Separate per-phase ASTs:** Simple individual types, but quadratic translation boilerplate
   as language front-ends and lowering passes multiply.

## Consequences
- **Positive:** Passes declare only the row fields and variant tags they actually read or
  produce; $O(1)$ array-backed field lookup avoids linked-list extensible-record overhead;
  dogfoods `polytropos` under realistic compiler load.
- **Negative:** Couples `frankenstein` tightly to `polytropos-plugin` and GHC typechecker
  plugin compatibility across GHC releases; slightly steeper onboarding for contributors used
  to plain ADTs.
- **Revisit If:** GHC compile times or type-error diagnostics on `OrganIR` become a recurring
  bottleneck despite `polytropos-plugin` improvements.