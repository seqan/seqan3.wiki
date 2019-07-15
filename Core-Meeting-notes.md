### 2019-07-15 (@marehr):

* We decided that we want to exclude code lines from code coverage that are unhittable. https://github.com/orgs/seqan/projects/4#card-23635880
* google tests and other google libraries live the ABSEIL philosophy that means `master` is always stable and should be used. We try to regularly update after releases the google version. The next version update is planned to after 3.0.1 release. https://github.com/orgs/seqan/projects/4#card-23541649, https://github.com/seqan/seqan3/issues/1165
* We decided that we allow detail test, but that we exclude those from CODE_COVERAGE to see that we cover only public-API. https://github.com/orgs/seqan/projects/4#card-23536063, https://github.com/seqan/seqan3/issues/1166
* We don't enforce to align `defaulted/deleted` in the comments on constructors. https://github.com/orgs/seqan/projects/4#card-21924834, https://github.com/orgs/seqan/projects/4#card-22452624, https://github.com/orgs/seqan/projects/4#card-23492183
* We put a magic header on c++ files that don't have a c++ extension, s.t. they get automated highlighted in the editor. https://github.com/orgs/seqan/projects/4#card-23488696, https://github.com/seqan/seqan3/issues/1167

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