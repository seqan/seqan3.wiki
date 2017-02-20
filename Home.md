# General information

* [[Modern Cpp]] recommended reading and video links
* [[CppSessions]]
* [[Pre-retreat schedule]]

# Ongoing discussions

External library discussions:
* [[Boost]] which modules will we depend on?
* [[SDSL|SDSL-Analysis]]
* [Cereal](https://github.com/USCiLab/cereal) for serialization?
* [RangeV3](https://github.com/ericniebler/range-v3) we definitely want this as replacement for infixes, modifiers...
* How do we deal with different namespaces? Import to `seqan3` or import to sub-namespace like `seqan3::sup`?
* ...?

Other discussions:
* [[Documentation]]
* [[Testing]]
* [[Use Concepts or not?]]
* [[Coding Style]]

# Draft documents and design proposals

## Meta

* [[Git Repository Structure]]
* [[File Naming and include conventions]]
* [[Initial requirements]] (dependencies, compilers, platforms)

## Code general
* [[Namespaces]]
* [[Classes and Structs]]
* [[Function parameters]]
* [[Thread Safety]]
* [[Exceptions]]
* [[Syntax]]


## Modules

* [[Argument Parser|Module:-Argument-Parser]] `seqan3/arg_parse`
* [[Alphabets|Module:-Alphabets]] `seqan3/alph`
* [[Containers|Module:-Containers]] `seqan3/containers`
* [[Alignments|Module:-Alignments]] `seqan3/align`
* [[Indexes|Module:-Indexes]] `seqan3/index`
* Input/Output `seqan3/io`
  * [[IO-General|Module:-IO-General]] (filesystem, compression...)
  * [[IO-Sequence|Module:-IO-Sequence]] (fasta, fastq...)
  * [[IO-Alignments|Module:-IO-Alignments]] (sam, bam, blast, ...)
  * [[IO-RNA-Structure|Module:-IO-RNA-Structure]]

Drafts for new modules:
* [[Align module]]

# Developer Retreat

* [[Schedule|Retreat Schedule]]