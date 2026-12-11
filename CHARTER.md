# What is the Nadiverse, and Why Create it?

The Nadiverse is a reimplementation of several fundamental layers of software for the sake of incorporating a variety of advanced design goals. These usually couple a central idea with efforts to keep up with the state of the art in surrounding code. The central idea is usually either semi-novel by dint of combining design aspects never before combined or an idea believed to be beneficial but that's fallen out of use.


## Overarching Thesis or Theme

The overarching theme is scale. In Sectile, for memory. In Ingolstadt, for the number of programming languages. In Indraprastha, for the number of natural languages. In Cellarius, for the amount of code. Efforts are made to address other aspects of scale alongside each constellation's central issue.


## The Constellations of the Nadiverse: Motivation & Architecture

The Nadiverse is wide-ranging, spanning the kernel, compiler, textual communication, and programming itself on scales and scopes aspiring to Niklaus Wirth's Oberon Project.


### Sectile: Page Clustered Superpaging

Page clustering is intended to shift the distribution of translations while superpaging on dense page size spectrum architectures from geometric to negative binomial with mode at the kernel allocation unit. Tessera is a machine model largely in Rocq to ground the models of kernels on for formal verification. Telix is a de novo kernel to serve as a vehicle for the page clustered superpaging while adopting state-of-the-art kernel algorithms. `pgcl` is a campaign of retrofits of page clustered superpaging meant to span Linux, FreeBSD, illumos, Zircon and seL4. Sectile is something of the north star of the entire effort; everything ultimately transitively serves it as opposed to vice-versa.

Sectile contains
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
  * Singularity/Midori-style support for higher-level safe languages in the kernel


### Ingolstadt: Massively Multilingual Compilation

With inspiration from the POPLOG compilation system and some impetus from wanting to incorporate ideas from Singularity and Midori within Telix, the central `frankenstein` compiler began with the intention to enable that effort by enabling interoperation between modules from free mixtures of languages. As Cellarius arose, intentions expanded to provide LSP-like functionality and to interoperate tightly coupled with its eventual coding REPL and IDE, `sarutahiko`.

Ingolstadt contains
- large-scale multilingualism
  * seamless FFI between numerous languages
  * compiling languages now suffering from compiler monocultures
- modelling semantics with algebraic effects
- category-theoretic infrastructure for
  * documentation and comment auditing
  * coding style
  * program transformation
  * program synthesis
- enabling Singularity/Midori support for higher-level safe languages in the kernel for Telix


### Indraprastha: Typed Textual Communication

i18n/l10n/g11n/a11y has too often been an oversight or been barred from making design demands on the broader ecosystem. Here, the intention is to use advanced type system features for things like the Fluent localisation system and the matching components for input. Ultimately, it serves all others, because textual output at minimum is needed by them all, and some require textual input, too.

Indraprastha contains
- leveraging advanced type systems for localisation and internationalisation frameworks
- integration with input methods
- extending coverage for accessibility e.g. Braille input and display
- integrating with machine translation assistance according to the translation field's norms
- enabling internationalisation, localisation, globalisation and accessibility Nadiverse-wide


### Cellarius: Autonomous Programming in the Large

The quantity of code involved for all of these is easily anticipated to be immense. Producing all this requires ascending up abstraction hierarchies to magnify the force of effort using higher-level programming languages, categorical frameworks for program transformation and synthesis and reasoning about progressively larger aggregations of code beyond just bringing mechanised effort to bear on the problem. Cellarius serves all of the others by being the instrument through which the code is produced.

Cellarius contains
- seeking "autonomous programming in the large"
- driving type-directed program synthesis with neural networks
- driving categorical program transformations with neural networks
- using neural networks to assist type-directed program synthesis internals
- AST-oriented editing tooling for neural networks' use
- ascending levels of code bundling hierarchy for increasing scales of program synthesis
- enabling the amount of programming required for the Nadiverse


## Engineering Principles and Non-Goals

- First-principles clean-room design in the Wirth/Oberon tradition, combining underused traditional ideas with state-of-the-art algorithms rather than layering patches onto legacy compromises.
- Types and formal models as load-bearing structure, not afterthoughts: Rocq/Tessera for kernels, row-polymorphic open ADTs and algebraic effects for compilers, strongly-typed Fluent/l10n for text, and Goguen-Burstall institutions/liquid types for synthesis.
- Local-first, forge-independent sovereignty: Multi-forge mirroring, cleanroom builds, and local/free-tier execution firewalls rather than single-vendor lock-in.
- Custom silicon and other hardware are non-goals barring the resources to pursue them. Smaller-scale exploratory ideas are limited to QEMU patching and, if feasible, FPGA CPUs.
- Indraprastha is paused until Cellarius increases coding throughput.
- Sectile is paused until Ingolstadt gets far enough to be able to assist with the formal verification for Telix and retrofitting for pre-existing kernels.


## The Current Horizon and Active Arcs

### Sectile

#### Tessera

The system model as a standalone object is complete, but hasn't been put to meaningful use yet that would enable debugging.

#### Telix

A second-round prototype was launched, but suspended awaiting infrastructure esp. `frankenstein` to become usable for it and hardware resources also.

#### `pgcl`

`pgcl` was suspended awaiting checking to be enabled by `frankenstein` in tandem with the ingestion of C, C++ and Rust as well as hardware resources for testing.


### Ingolstadt

The long arc is converting the old use of the flagship compilers' front ends to a unified program. The shorter-term arc is using `polytropos` row-polymorphic open ADTs to enable `OrganIR` tree decoration in a manner akin to how OCaml does in lieu of Trees That Grow.


### Indraprastha

The speed of producing code isn't up to a point where there are resources to divert to this just yet. A small `vyasa` repo was begun, but was almost immediately suspended until coding bandwidth increases.


### Cellarius

The `yamaarashi` orchestrator is having design limitations that severely hampered code production lifted by presenting a broader repertoire of categorical operations as MCP tool capabilities, which spawned the further tasks of bounding prompts and automatic subdivision of task packets and dependency-scoped library repertoire indexing. There is potential to further extend `yamaarashi` to operate on larger hierarchical aggregates of code like packages and package suites/constellations above just modules.
