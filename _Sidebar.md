# Code Guide

  * [[Introduction]] to SeqAn3
  * Modern C++
    * [[C++17]]
    * [[Concepts TS]]
    * [[Ranges]]
    * [[Stong Types]]
  * [[General Design Decisions]]
  * [[Library structure]]
  * [[File structure and naming]]
  * [[General formatting]]
  * [[Functions]]
  * [[Metafunctions]]
  * [[Classes and Structs]]
  * [[Dynamic and Static Polymorphism]]
  * [[Design Patterns]]

# Infrastructure

  * [[Git repositories]] -- what to find where
  * [[Git workflow]] -- how to create commits and pull requests
  * [[Contributor License Agreement]] -- you need to sign this
  * [[Software Management]]
  * [[Continuous Integration]]
  * [[Documentation]]
  * [[Tests]]
  * [→CodeReview](https://arne-mertz.de/2017/12/code-reviews-why/)

# Modules

* [[argument_parser|Module:-Argument-Parser]]
* [[alphabet|Module:-Alphabets]]
* [[ranges|Module:-Ranges]]
* [[alignments|Module:-Alignments]]
  * core
  * pairwise
  * pairwise (Myers)
  * multiple
* [[find|Module:-Find]]
* [[indexes|Module:-Indexes]]
* io
  * [[core|Module:-IO-General]] tokenisation, virtual_stream
  * [[sequence|Module:-IO-Sequence]] (Fasta, Fastq...)
  * [[alignments|Module:-IO-Alignments]] (SAM/BAM/CRAM, Blast)
  * [[rna_structure|Module:-IO-RNA-Structure]]
  * [[annotation|Module:-IO-Annotation]] (GTF, GFF...)