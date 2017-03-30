# Indention, general formatting

  * always indent by **four spaces**, no tabs allowed
  * indent every scope, except namespaces
  * always place opening brace on newline
  * no trailing whitespaces. EVER.
  * maximum line length is 120.

# Spacing around elements

Some basic rules:
  * semicolon, comma `;`, `,`  – never a space before, always a newline or space after
  * arithmetic `+`, `-`, `*`, `/` – always a space before, always a newline or space after
  * logical `&&` `||` – always a space before, always a newline or space after (do not use alternative `and`, `or`)
  * bitshift `<<`, `>>` – always a space before, always a newline or space after 
  * subscript `[`, `]` never a space before either, never a space after `[`
  
Paranthesis `(` and `)`:
  * do not use for casts, use c++ style casts instead (usually `static_cast<>()`)
  * do not use for initialization, use brace-initialization instead `{}`
  * `for`, `if`, `while` – space between keyword and `(`, no space after `(`; no space before, newline after `)`
