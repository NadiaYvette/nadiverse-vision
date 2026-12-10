# What is the Nadiverse, and Why Create it?

The Nadiverse is a reimplementation of several fundamental layers of software for the sake of incorporating a variety of advanced design goals. These usually couple a central idea with efforts to keep up with the state of the art in surrounding code. The central idea is usually either semi-novel by dint of combining design aspects never before combined or an idea believed to be beneficial but that's fallen out of use.


## Overarching Thesis or Theme

The overarching theme is scale. In Sectile, for memory. In Ingolstadt, for the number of programming languages. In Indraprastha, for the number of natural languages. In Cellarius, for the amount of code. Efforts are made to address other aspects of scale alongside each constellation's central issue.


## The Constellations of the Nadiverse

### Sectile: Page Clustered Superpaging

Page clustering is intended to shift the distribution of translations while superpaging on dense page size spectrum architectures from geometric to negative binomial with mode at the kernel allocation unit. Tessera is a machine model largely in Rocq to ground the models of kernels on for formal verification. Telix is a de novo kernel to serve as a vehicle for the page clustered superpaging while adopting state-of-the-art kernel algorithms. `pgcl` is a campaign of retrofits of page clustered superpaging meant to span Linux, FreeBSD, illumos, Zircon and seL4. Sectile is something of the north star of the entire effort; everything ultimately transitively serves it as opposed to vice-versa.

### Ingolstadt: Massively Multilingual Compilation

With inspiration from the POPLOG compilation system and some impetus from wanting to incorporate ideas from Singularity and Midori within Telix, the central `frankenstein` compiler began with the intention to enable that effort by enabling interoperation between modules from free mixtures of languages. As Cellarius arose, intentions expanded to provide LSP-like functionality and to interoperate tightly coupled with its eventual coding REPL and IDE, `sarutahiko`.

### Indraprastha: Typed Textual Communication

i18n/l10n/g11n/a11y has too often been an oversight or been barred from making design demands on the broader ecosystem. Here, the intention is to use advanced type system features for things like the Fluent localisation system and the matching components for input. Ultimately, it serves all others, because textual output at minimum is needed by them all, and some require textual input, too.

### Cellarius: Autonomous Programming in the Large

The quantity of code involved for all of these is easily anticipated to be immense. Producing all this requires ascending up abstraction hierarchies to magnify the force of effort using higher-level programming languages, categorical frameworks for program tranformation and synthesis and reasoning about progressively larger aggregations of code beyond just bringing mechanised effort to bear on the problem. Cellarius serves all of the others by being the instrument through which the code is produced.


## Engineering Principles and Non-Goals

There is a disparate enough set of considerations applying to the constellations that it's difficult to provide a unified set of engineering principles and non-goals.


## The Current Horizon and Active Arcs

### Sectile

#### Tessera

The system model as a standalone object is complete, but hasn't been put to meaningful use yet that would enable debugging.

#### Telix

A second-round prototype was launched, but suspended awaiting infrastructure esp. `frankenstein` to become usable for it and hardware resources also.

#### `pgcl`

`pgcl` was suspended awaiting checking to be enabled by `frankenstein` in tandem with the ingestion of C, C++ and Rust as well as hardware resources for testing.


### Ingolstadt

The long arc is converting the old use of the flagship compilers' front ends to a unified program. The shorter-term arc is using `polytropos` row-polymorphic open ADTs to enable `OrganIR` tree decoration in a manner akin to Trees That Grow. I think OCaml may do something of this kind.


### Indraprastha

The speed of producing code isn't up to a point where there are resources to divert just yet. A small `vyasa` repo was begun, but was almost immediately suspended until bandwidth increases.


### Cellarius

The `yamaarashi` orchestrator is having design limitations that severely hampered code production lifted by presenting a broader repertoire of categorical operations as MCP (tool?) capabilities. There is potential to further extend `yamarashi` to operate on larger hierarchical aggregates of code like packages and package suites/constellations above just modules.
