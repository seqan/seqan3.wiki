[[OLD_HOME]]

## Organization

* [[Group Organization]] -- Never miss a meeting!
* [[Core Meeting notes]] -- Summary of strategy meetings for design decisions.

## General Reading

On Modern C++ and design patterns used in SeqAn:

* [[Modern Cpp]] -- A list of recommended readings of modern C++
* [[Concepts TS]] -- a small guide to C++ Concepts
* [[Dynamic and Static Polymorphism]]
* [[Ranges]] -- a small guide to C++ Ranges
* [[Strong Types]] -- a small guide to use strong types for expressive coding
* [CRTP](https://www.fluentcpp.com/2017/05/12/curiously-recurring-template-pattern/) -- the Curiously Recurring Template Pattern

## Library Coding Guide

  * [[Library structure]] -- filesystem, module and namespace hierarchies
  * [[File structure and naming]] -- where to find/put what inside a file
  * [[General formatting]] -- Spacing, Indention, Alignment and Naming
  * [[Functions]] -- functions, arguments, return types...
  * [[Metafunctions]] -- "functions" always evaluated at compile time

from old_home:
  * [[Classes and Structs]] -- 
  * [[General Design Changes]]
  * [[Style-Guide]]
  * [[Namespaces]]
  * [[Function parameters]]
  * [[Thread Safety]]
  * [[Exceptions]]

TODO: rework or remove these:
  * [[General Design Decisions]] 
  * [[Design Patterns]]

## Infrastructure

### Hosting / version control / contributing:

  * The [[Git repositories]] -- what to find where
  * The [[Git workflow]] -- how to create commits and pull requests
  * The [[Contributor License Agreement]] -- you need to sign this
  * [Good Code Reviews](https://arne-mertz.de/2017/12/code-reviews-why/) -- worth reading
  * The [[Software Management]]

### Documentation
  * [[Setup|Setting up Documentation]]
  * [[Guidelines for Writing|Writing Documentation]]
  * [[Document Concepts|Document Concepts]]

### Testing
  * [[Unit tests|Tests]] -- Maintaining correctness
  * [[Benchmarks]] -- Maintaining performance
  * [[Continuous Integration]]

### Deployment:
  * ?

## HowTos

  * [[Write a View|HowTo: Write a View]]

## Migrating from SeqAn2

TODO

## Modules

Documents on high-level design decisions in certain modules:

* [[argument_parser|Module:-Argument-Parser]]
* [[alphabet|Module:-Alphabets]]
* [[ranges|Module:-Ranges]]
* [[alignments|Module:-Alignments]]
  * core
  * pairwise
  * pairwise (Myers)
  * [[multiple|Module:-Multiple-Sequence-Alignment]]
  * [[score|Module:-Score Class]]
* [[find|Module:-Find]]
* [[graph|Module:-Graph]]
* [[search|Search Module]]
* io
  * [[core|Module:-IO-General]] tokenisation, virtual_stream
  * [[sequence|Module:-IO-Sequence]] (Fasta, Fastq...)
  * [[alignments|Module:-IO-Alignments]] (SAM/BAM/CRAM, Blast)
  * [[rna_structure|Module:-IO-RNA-Structure]]
  * [[annotation|Module:-IO-Annotation]] (GTF, GFF...)


## Specifications

  * I/O
     * [[Tokenization]] -- Specification of Tokenization
     * [[Stream]] -- Streams in SeqAn3