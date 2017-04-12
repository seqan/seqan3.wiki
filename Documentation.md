# Doxygen

## Installation

TODO

## Configuration

Edit`Doxyfile`, set:
```
PROJECT_NAME           = "SeqAn3"
INPUT                  = /where/is/seqan3/include
STRIP_FROM_INC_PATH    = /where/is/seqan3/include
OUTPUT_DIRECTORY       = /where/should/it/go
RECURSIVE              = YES
EXCLUDE_SYMBOLS        = detail
INLINE_INHERITED_MEMB  = YES
```

## Style used

  * Qt-Style, i.e. documentation begins with `//!` or `/*!`, not `///` or `/**`
  * Commands begin with `\`, not with `@`