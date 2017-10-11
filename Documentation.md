Currently [doxygen](http://www.stack.nl/~dimitri/doxygen/) is being used. At a later point in time we want to re-evaluate [standardese](https://github.com/foonathan/standardese). See also the [issue on the concepts ts](https://github.com/foonathan/standardese/issues/58).

# Setup

## Installation

TODO

## Configuration

Documentation for users of SeqAn3 shall be generated with these custom settings:
```ini
PROJECT_NAME           = "SeqAn3"
INPUT                  = /where/is/seqan3/include
STRIP_FROM_PATH        = /where/is/seqan3/include
STRIP_FROM_INC_PATH    = /where/is/seqan3/include
OUTPUT_DIRECTORY       = /where/should/it/go
RECURSIVE              = YES
DISABLE_INDEX          = YES
GENERATE_TREEVIEW      = YES
INLINE_INHERITED_MEMB  = YES
HAVE_DOT               = YES
COLLABORATION_GRAPH    = NO
TEMPLATE_RELATIONS     = YES
DOT_IMAGE_FORMAT       = svg
INTERACTIVE_SVG        = YES
ENABLE_PREPROCESSING   = YES
MACRO_EXPANSION        = YES
EXPAND_ONLY_PREDEF     = YES
PREDEFINED             = "CEREAL_SERIALIZE_FUNCTION_NAME=serialize" \
                         "CEREAL_LOAD_FUNCTION_NAME=load" \
                         "CEREAL_SAVE_FUNCTION_NAME=save" \
                         "CEREAL_LOAD_MINIMAL_FUNCTION_NAME=load_minimal" \
                         "CEREAL_SAVE_MINIMAL_FUNCTION_NAME=save_minimal"
```

For the user documentation add:
```ini
EXCLUDE_SYMBOLS        = detail
PREDEFINED             += NDEBUG
```

For the developer documentation *instead* add:
```ini
ENABLED_SECTIONS       = DEV
EXTRACT_PRIVATE        = YES
```

# Writing Documentation

## Rules

  1. Document **everything**. At least with at a `\brief` description.
  2. Use British English.

## Style

  * Qt-Style, i.e. documentation begins with `//!` or `/*!`, not `///` or `/**`
  * Commands begin with `\`, not with `@`

## User documentation vs developer documentation

There are two "documentation targets", one for users of the library and one for developers of the library. See above on how to build these targets.

Usually everything in the namespace `seqan3`, `seqan3::view` and `seqan3::literal` shall be documented for the user and all documentation in these namespaces is **visible to the user by default** via the instructions above.

On the other hand all documentation in namespace `seqan3::detail`, all private class members (static or not) and all code inside an `#ifndef NDEBUG` block, are only included **in the developer documentation** (which is also the desired behaviour).

In the following situations you might want to restrict something to the developer documentation that would be in the user documentation by default:
  * `protected` class members: often these are implementation detail, because the inheritance is only relevant to library developers. In this case insert a `\privatesection` command at the beginning of the section in the code (this can be reverted by inserting a `\publicsection` later again).
  * `public` non-static class data members of POD types: as per [[Classes and Structs]] PODTypes are preferable in many situations, but they don't allow you to make data members private. In these cases where you also gave a data member a `_` prefix, you should also hide it from the user documentation by `\privatesection` / `\publicsection`
  * any other more sophisticated documentation aimed at developers, e.g. "When sub-classing the CRTP base class, remember to...": Wrap the region in `\cond DEV` followed by `\endcond` later.

## Annotating general

The order of entries in a documentation block shall be
1. \TYPE (e.g `\file`, `\class` ...) [this is only required for `\file` and if the definition is otherwise excluded]
1. `\brief Brief description.` [everything should always have this; ENDS WITH A FULL STOP]
1. `\ingroup (SUB-)MODULENAME` [every non-member shall provide this]
1. `\author FIRST_NAME SECOND_NAME EMAIL` [only files should have this]
1. `\tparam example_type Description of template parameter.` [Only templates have this. Should contain any constraints on the parameter, e.g. `Must satisfy seqan3::alphabet_concept.`]
1. `\param foo Description of foo parameters.` [Only functions have this]
1. `\details One-line detail comment.` OR
```

\details

Multi-line
Detailed description.
```

## Annotating functions

All functions shall additionally provide the following paragraphs in their `\details` section :
1. `\par Complexity` A statement on the complexity, with an O-notation term, e.g. (\f$O(1)\f$).
1. `\par Exceptions` [The level of exception safety (see [[Exceptions]]). Independent of this any user defined exceptions possibly thrown, shall be annotated with `\throws` before the `\details` section]
1. `\par Thread safety` The level of thread safety (see [[Thread Safety]]).

## Handling shortcomings of Doxygen

### Concepts

Doxygen doesn't handle concepts at all, the current behaviour is:
  * **(variable) concept definition:** Should be escaped completely and documented as an interface.
  * **constrained templates:** are usually handled ok, an exception are local definitions with `requires requires` which can cause problems and should be escaped with `\cond` ... `\endcond`
  * **constrained function templates:** to prevent the entire requires clause from being added to the return type, move the required clause between function signature and body (instead of between template header and signature)

Examples:

```c++
//!\brief Value metafunction that returns the `value_size` defined inside an alphabet type.
//!\tparam alphabet_type Must provide a `value_size` static member.
template <typename alphabet_type>
//!\cond
    requires requires (alphabet_type c) { alphabet_type::value_size; }
//!\endcond
struct alphabet_size
{
    //!\brief The alphabet's size.
    static constexpr underlying_rank_t<alphabet_type> value = alphabet_type::value_size;
};