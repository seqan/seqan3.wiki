


## Getting started
* Get to know SeqAn3 with our [tutorial](http://docs.seqan.de/seqan/3-master-user/usergroup1.html)
* [[Build and testing our library|Tests]]

## Important life hacks
* [[SSH]] -- ssh in connection with the fu-berlin servers

## Guidelines
 * [[Coding guideline]] Coding Guideline
 * [[Documentation Guideline|Writing Documentation]]
 * [[Git Guideline]] Git Guideline

## General Reading

### C++
On Modern C++ and design patterns used in SeqAn:

* [SeqAn3 architecture](https://refubium.fu-berlin.de/handle/fub188/30952) -- Dissertation von Hannes Hauswedell
* [[Modern Cpp]] -- A list of recommended readings of modern C++
* [[CppSessions]] -- Slides to former cpp sessions about modern C++
* [[Concepts TS]] -- a small guide to C++ Concepts
* [[Dynamic and Static Polymorphism]]
* [[Ranges]] -- a small guide to C++ Ranges
* [CRTP 🔗](https://www.fluentcpp.com/2017/05/12/curiously-recurring-template-pattern/) -- the Curiously Recurring Template Pattern

### Others

* [[Agile Project Execution]] -- Be an agile samurai ⚔️! 
* [Good Code Reviews🔗](https://arne-mertz.de/2017/12/code-reviews-why/) -- worth reading
* [[SeqAn3 design decisions]]




[[Archive 2021-10]]: Old Wiki



## Other links

* [Weekly Todos](https://trello.com/b/r9hqtYLq/weekly-todos) -- Our Trello Board :question:

* [[Core Meeting notes]] -- Summary of strategy meetings for design decisions.
* [[Retrospectives]] -- How we conquer the world!

* [[Group Organization]] -- Never miss a meeting! :question:

* Ideas on [[Git Repository Structure]] :question:

* ~[[Continuous Integration]]~ -> sollte enrico neu schreiben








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