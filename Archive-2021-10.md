## Organization

* [Weekly Todos](https://trello.com/b/r9hqtYLq/weekly-todos) -- let's track our weekly progress
* [[Agile Project Execution]] -- Be an agile samurai ⚔️! 
* [[Group Organization]] -- Never miss a meeting!
* [[Retrospectives]] -- How we conquer the world!
* [[Core Meeting notes]] -- Summary of strategy meetings for design decisions.
* ~[[Initial requirements]] (Seqan3 dependencies, compilers, platforms)~ -> outdated

## General Reading

On Modern C++ and design patterns used in SeqAn:

* [[Modern Cpp]] -- A list of recommended readings of modern C++
* [[CppSessions]] -- Slides to former cpp sessions about modern C++
* [[Concepts TS]] -- a small guide to C++ Concepts
* [[Dynamic and Static Polymorphism]]
* [[Ranges]] -- a small guide to C++ Ranges
* ~[[Strong Types]] -- a small guide to use strong types for expressive coding~ -> no link
* [CRTP 🔗](https://www.fluentcpp.com/2017/05/12/curiously-recurring-template-pattern/) -- the Curiously Recurring Template Pattern

## Library Coding Guide

  * ~[[Library structure]] -- filesystem, module and namespace hierarchies~ -> moved to Coding Guideline
  * ~[[File structure and naming]] -- where to find/put what inside a file~ -> moved to Coding Guideline
  * ~[[General formatting]] -- Spacing, Indention, Alignment and Naming~ -> moved to Coding Guideline
  * ~[[Functions]] -- functions, arguments, return types...~ -> moved to Coding Guideline
  * ~[[Metafunctions]] -- "functions" always evaluated at compile time~ -> moved to Coding Guideline
  * ~[[Exceptions]] -- exception safety guarantees, `noexcept` specifier~ -> moved to Coding Guideline

from old_home:
  * [[Classes and Structs]] -- 
  * [[General Design Changes]]
  * [[Style-Guide]]
  * [[Namespaces]]
  * [[Function parameters]]
  * [[Thread Safety]]

TODO: rework or remove these:
  * [[General Design Decisions]] 
  * [[Design Patterns]]

## Infrastructure

### Hosting / version control / contributing:

  * The [[Git Repository Structure]] -- what to find where
  * The [[Git workflow]] -- how to create commits and pull requests
  * The [[Contributor License Agreement]] -- you need to sign this
  * [Good Code Reviews🔗](https://arne-mertz.de/2017/12/code-reviews-why/) -- worth reading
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

### Miscellaneous
  * [[SSH]] -- ssh in connection with the fu-berlin servers

## HowTos

  * [[Write a View|HowTo: Write a View]]

## Migrating from SeqAn2

TODO

## Modules

Documents on high-level design decisions in certain modules:

* [[Argument Parser|Module:-Argument-Parser]] `seqan3/argument_parser`
* [[Alphabet|Module:-Alphabets]] `seqan3/alphabet`
* [[ranges|Module:-Ranges]]
  * [[Containers|Module:-Containers]] `seqan3/containers`
* [[Alignment|Module:-Alignments]] `seqan3/alignment`
  * core
  * pairwise
  * pairwise (Myers)
  * [[multiple|Module:-Multiple-Sequence-Alignment]]
  * [[score|Module:-Score Class]]
* [[find|Module:-Find]]
* [[graph|Module:-Graph]]
* [[search|Search Module]]
* [[Indexes|Module:-Indexes]] `seqan3/index`
* Input/Output `seqan3/io`
  * [[stream|Module:-IO-General]] tokenisation, virtual_stream
  * [[Sequence|Module:-IO-Sequence]] (Fasta, Fastq...)
  * [[Alignment|Module:-IO-Alignments]] (SAM/BAM/CRAM, Blast)
  * [[Structure|Module:-IO-RNA-Structure]] (vienna)
  * [[annotation|Module:-IO-Annotation]] (GTF, GFF...)

Drafts for new modules:
* [[Align module]]

## External Submodules

* [[SDSL|SDSL-Analysis]]

## Specifications

  * I/O
     * [[Tokenization]] -- Specification of Tokenization
     * [[Stream]] -- Streams in SeqAn3