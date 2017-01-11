* use `.hpp` instead of `.h`
* make "public headers" that contain the `namespace seqan3` code and `_impl.hpp` that contain non-API stuff
* every "public header" should be self-contained, i.e. include all other headers that it needs → don't rely on one huge meta-header per module
* use `#pragma once` (?)