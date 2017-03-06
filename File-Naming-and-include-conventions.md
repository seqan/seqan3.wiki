* use `.hpp` instead of `.h`
* make "public headers" that contain the `namespace seqan3` code and possibly `_impl.hpp` headers if there is a lot of implementation code
* every "public header" should be self-contained, i.e. include all other headers that it needs → don't rely on one huge meta-header per module
* use `#pragma once`