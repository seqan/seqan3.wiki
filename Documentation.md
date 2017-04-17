# Doxygen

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

## Style used

  * Qt-Style, i.e. documentation begins with `//!` or `/*!`, not `///` or `/**`
  * Commands begin with `\`, not with `@`