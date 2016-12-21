Recommended reading:
* [CppCoreGuidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
* [Easy start to C++17](http://www.heise.de/developer/artikel/C-17-Kleinvieh-macht-auch-Mist-3324790.html) [in German]

More details on C++17:
* [C++17 and TSs](https://isocpp.org/blog/2016/04/2016-03-post-jacksonville-mailing-available)
* [C++17 STL](http://llvm.org/devmtg/2016-03/Presentations/Clang-LibCPlusPlus-CPlusPlusStandard.pdf)
* [Where is Vectorization in C++?](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0193r1.html)
* [C++17 final features presentation](https://codeplay.com/public/uploaded/filehost/0cbdaf_c++17post-oulu2016.pdf)

External library discussions:
* [[Boost]] which modules will we depend on?
* [[SDSL|SDSL-Analysis]]
* [Cereal](https://github.com/USCiLab/cereal) for serialization?
* [RangeV3](https://github.com/ericniebler/range-v3) we definitely want this as replacement for infixes, modifiers...
* How do we deal with different namespaces? Import to `seqan3` or import to sub-namespace like `seqan3::sup`?
* ...?

Cpp Sessions:
  1. [[Roadmap]]
  1. [[Introduction]]
  1. [[Constructors and Initialization|Session:-Initialization,-Construction,-Deconstruction]]
  1. [[Pointer types and memory management|Session:-Pointer-types-and-memory-management]]
  1. [[Move semantics, Reference types, Rule-of-5|Session:-Move-semantics,-Reference-types,-Rule-of-5]]
  1. [[Compile time constants and constexpr-essions|Session:-Compile-time-constants-and-constexpr]]
  1. [[Functional programming with C++|Session:-Functional-programming-with-C++]]
  1. [[Exception Safe Code|Session:-Exception-Safe-Code]]

Other discussions:
* [[Documentation]]
* [[Testing]]
* [[Use Concepts or not?]]
* [[Coding Style]]


Drafts for new modules:
* [[Align module]]