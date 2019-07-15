


### 2019-07-01 (@smehringer):

* Let's wait for c++20 until we decide what needs to be done exactly for the 3.1.0 release
* Const iterability of our views will still be supported even if the concept is broken itself.
* Executors will be modelled as config elements that you can pass than alignment/search config element.
* Alignment result and Search result should always return a tuple of which sequence was aligned against which other / which sequences was found in which database sequence. 

### 2019-06-24 (@h-2):

* No tests for `::detail` anymore:
  * All detail code is there for some non-detail code
  * Full code coverage should be reached with public interfaces (This will also detect dead code paths) 
  * Complex public interfaces need to be tested by small unit tests
  * Exceptions:
    * Detail functions that will most likely become public
    * Stand alone-components that are used in multiple contexts (likely stuff from core)
* CMake version:
  * minimum version for config is 3.4
  * minimum version for **all** test is 3.7.
  * we should add an extra test that only tests the config
* std::hash overloads for ranges should not be linear, see https://github.com/seqan/seqan3/issues/1122
* updated style-guide in regard to newlines in function bodies.