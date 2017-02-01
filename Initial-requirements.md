## c++ language and features

* C++17
* Concepts(?)
* *optionally* OpenMP

## compilers

* GCC >= 7

## operating systems

* anything that GCC runs on

## external libraries

### hard dependencies

SeqAn3 will not work without:

* sdsl
* range-v3
  * meta (tiny metaprogramming library included with range-v3)
* cereal
  * rapidjson (tiny json library included with range-v3)
  * rapidxml (tiny xml library included with range-v3)

### optional dependencies

* umesimd (or is this required?)
* zlib + boost-iostreams [**not header-only**]
* bzip2 + boost-iostreams [**not header-only**]

