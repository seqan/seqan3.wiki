TODO TOC

# Short version

Our C++ style has some similarites to the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html), but with some differences. The only major changes from SeqAn2 are the switch to snake case and some things related to modern C++.

Some of the notable decisions:
  * indent is 4 characters, **no tabs**; always indent, except for namespaces
  * every `{` on it's own newline
  * we use `snake_case` for everything
     * always in **lower case**, except for:
     * `enum` values, and macros (which are used very rarely) in all-caps
  * maximum width of a line is 120 characters
  * align things if it makes code more readable

Here is a basic example that already covers a lot of the rules:

```c++

struct my_class
{
    uint32_t my_member{7};
    uint32_t my_member2;
};

template <typename input_type>
    requires input_range_concept<input_type>
inline void my_lex_compare(input_type && left, input_type && right)
{
    for (auto && elem
}
TODO
```

# Header Files

## General notes
  * **header-only:** SeqAn is a header-only library and all functionality is implemented in header files.
  * **extension:** Header files have the extension `.hpp`.
  * **self-contained:** every header shall include every other header that it needs.
  * `seqan3/core.hpp`: every header that doesn't include another SeqAn3 header shall include `seqan3/core.hpp`.
  * **visibility:** every header that is not in a `detail` subfolder or contains `_detail` in it's name is considered part of the API and may be directly included by users of the library.

## Contents

  1. **Copyright notice:**
     1. Copy from the [license file](https://github.com/seqan/seqan3/blob/master/LICENSE) or another header.
     2. Update the year if necessary.
     3. Add yourself to the Author line *below the copyright*.
  2. **Single-inclusion:** `#pragma once` ([more information](https://en.wikipedia.org/wiki/Pragma_once)); we don't use header guards.
  3. **Names and order of includes:** (an empty line between each block, sorted alphabetically within)
     1. C system headers (rarely)
     2. C++ Standard Library headers
     3. SDSL headers (in `<>`)
     4. Ranges-V3 headers (in `<>`)
     5. SeqAn3 headers (also in `<>` !)
     6. *the rest of the file*

## Example

```c++
// ============================================================================
//                 SeqAn - The Library for Sequence Analysis
// ============================================================================
//
// Copyright (c) 2006-2017, Knut Reinert & Freie Universitaet Berlin
// Copyright (c) 2016-2017, Knut Reinert & MPI Molekulare Genetik
// All rights reserved.
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are met:
//
//     * Redistributions of source code must retain the above copyright
//       notice, this list of conditions and the following disclaimer.
//     * Redistributions in binary form must reproduce the above copyright
//       notice, this list of conditions and the following disclaimer in the
//       documentation and/or other materials provided with the distribution.
//     * Neither the name of Knut Reinert or the FU Berlin nor the names of
//       its contributors may be used to endorse or promote products derived
//       from this software without specific prior written permission.
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
// AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
// IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
// ARE DISCLAIMED. IN NO EVENT SHALL KNUT REINERT OR THE FU BERLIN BE LIABLE
// FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
// DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
// SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
// CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
// LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY
// OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH
// DAMAGE.
//
// ============================================================================
// Author: Hannes Hauswedell <hannes.hauswedell AT fu-berlin.de>
// ============================================================================

#pragma once

#include <any>
#include <type_traits>
#include <vector>

#include <range/v3/view/drop.hpp>
#include <range/v3/view/take.hpp>

#include <seqan3/container/concepts.hpp>

// here comes the code
```

## Exceptions

### Headers only in Debug
In some cases you need headers only in DEBUG mode, e.g. when `static_assert`ing a concept. In these cases you may include the header inside the DEBUG block, but only if this actually improves readability of the file.

*10 different DEBUG block which each include different headers **do not** improve readability, in this case please move everything to an extra `_detail.hpp`.*

# Namespaces

## SeqAn namespaces


  * `namespace seqan3`: everything, except the following exceptions
  * `namespace seqan3::detail`: all free/global functions, metafunctions, static variables and class definitions that are considered implementation detail and **not part of the API**
    * if you write lot's of code that is specific to a module or file and may collide with other implementations, you can create sub-namespaces under `detail`
  * `namespace seqan3::literals`: seqan-defined literals
  * `namespace seqan3::action`: seqan-defined actions
  * `namespace seqan3::view`: seqan-defined views
  * `namespace std`: overloads of `std::` functions like  `std::begin` (rarely)
  * nothing should be in the global namespace
  * never have `using namespace ...` in a header file

## Syntax

  * braces go on newline
  * closing braces shall be documented
  * there is no indention!
  * for better readability and because we don't indent, nested namespaces are not declared inside parent, but separately and with full name

## Example

```c++
namespace seqan3::detail
{

void my_non_public_function()
{
   // ...
}

} // namespace seqan3::detail 

namespace seqan3
{

void my_public_function()
{
    detail::my_non_public_function();
    // ...
}

} // namespace seqan3
```