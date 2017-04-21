Currently [doxygen](http://www.stack.nl/~dimitri/doxygen/) is being used. At a later point in time we want to re-evaluate [standardese](https://github.com/foonathan/standardese). See also the [issue on the concepts ts](https://github.com/foonathan/standardese/issues/58).

# Setup

## Installation

TODO

## Configuration

Documentation for users of SeqAn3 shall be generated with these custom settings:
```
PROJECT_NAME           = "SeqAn3"
INPUT                  = /where/is/seqan3/include
STRIP_FROM_PATH        = /where/is/seqan3/include
STRIP_FROM_INC_PATH    = /where/is/seqan3/include
OUTPUT_DIRECTORY       = /where/should/it/go
RECURSIVE              = YES
EXCLUDE_SYMBOLS        = detail
INLINE_INHERITED_MEMB  = YES
PREDEFINED             = NDEBUG
```

Developers set the following additionally/differently:
```
EXCLUDE_SYMBOLS        = 
ENABLED_SECTIONS       = DEV
EXTRACT_PRIVATE        = YES
PREDEFINED             =
```

# Writing Documentation

## Rules

  1. document **everything**. At least with at a `\brief` description.

## Style

  * Qt-Style, i.e. documentation begins with `//!` or `/*!`, not `///` or `/**`
  * Commands begin with `\`, not with `@`

## User documentation vs developer documentation

There are two "documentation targets", one for users of the library and one for developers of the library. See above on how to build these targets.

Usually everything in the namespace `seqan3`, `seqan3::view` and `seqan3::literal` shall be documented for the user and all documentation in these namespaces is **visible to the user by default** via the instructions above.

On the other hand all documentation in namespace `seqan3::detail`, all private class members (static or not) and all code inside an `#ifndef NDEBUG` block, are only included **in the developer documentation** (which is also the desired behaviour).

In the following situations you might want to restrict something to the developer documentation that would be in the user documentation by default:
  * `protected` class members: often these are implementation detail, because the inheritance is only relevant to library developers. In this case insert a `\privatesection` command at the beginning of the section in the code (this can be reverted by inserting a `\publicsection` later again).
  * `public` non-static class data members of POD types: as per [[Classes and Structs]] PODTypes are preferable in many situations, but they don't allow you to make data members private. In these cases where you also gave a data member a `_` prefix, you should also hide it from the user documentation, either by `\privatesection` / `\publicsection` or by `\cond DEV` followed by `\endcond` later.
