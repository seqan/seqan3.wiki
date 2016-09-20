Recommended reading:
* [CppCoreGuidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
* [Easy start to C++17]() [in German]

More details on C++17:
* [C++17 and TSs](https://isocpp.org/blog/2016/04/2016-03-post-jacksonville-mailing-available)
* [C++17 STL](http://llvm.org/devmtg/2016-03/Presentations/Clang-LibCPlusPlus-CPlusPlusStandard.pdf)
* [Where is Vectorization in C++?](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0193r1.html)
* [C++17 final features presentation](https://codeplay.com/public/uploaded/filehost/0cbdaf_c++17post-oulu2016.pdf)

External library discussions:
* [[Boost]] which modules will we depend on?
* [[SDSL]]
*

Cpp Sessions:
  1. [[Roadmap]]
  1. [[Introduction]]
  1. [[Constructors and Initialization|Session:-Initialization,-Construction,-Deconstruction]]
  1. ...

Other discussions:
* [[Documentation]]
* [[Testing]]
* [[Use Concepts or not?]]


Use this testing framework instead of rolling our own:
* https://github.com/onqtam/doctest
* also look at other ones

Important Decisions:

* Use Concepts TS or "Concepts without Concepts"
  - https://en.wikipedia.org/wiki/Concepts_(C%2B%2B)
  - http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4377.pdf
  - http://cplusplus.github.io/concepts-ts/
  - "Concepts without Concepts" https://akrzemi1.wordpress.com/2016/03/21/concepts-without-concepts/

* Depend on Boost or not?

Boost modules that would make sense to use:
* hana (metaprogramming and constexpr voodoo): http://boostorg.github.io/hana/
* iostreams (iostreams, memory mapping and optional compression) but minus the regex-part and compression optional: http://www.boost.org/doc/libs/1_61_0/libs/iostreams/doc/index.html
* cannot use boost::serialization because it is not header-only, maybe use cereal instead?
* ...?
* definitely nothing that is now in the STL!