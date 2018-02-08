Links:
  * Boost: http://www.boost.org/doc/libs/1_58_0/doc/html/program_options.html
  * follow POSIX guidelines: http://bioportal.weizmann.ac.il/course/prog2/tutorial/essential/attributes/_posix.html
  * a modern c++ standalone arg-parser: https://github.com/adishavit/argh
  * https://www.gnu.org/software/libc/manual/html_node/Argument-Syntax.html


Possible interface:
```c++
// positional option
// in order, required (except if last one is a list?)
add_positional_option(value_type & save_place,      // myOptions.outputFile (std::string)
                      std::function<bool(value_type const&)> && validator = [] (value_type const&) { return true; },
                      std::string const & description
                      );

// non-valued option (existance is true/false)
add_flag(char const short_id,            // -f
         std::string const & long_id,    // --fast
         bool & save_place,              // myOptions.fastMode (bool)
         std::string const & description // "fast mode is switched on"
         );

// valued option
add_option(char const short_id,            // -o
           std::string const & long_id,    // --output
           value_type & save_place,        // myOptions.outputFile (std::string)
           std::function<bool(value_type const&)> && validator = [] (value_type const&) { return true; },
           std::string const & description // "give the name of an output file."
           );
```

`savePlace` would be an existing variable that also defines the type of the argument. `savePlace` can be set to a default value upon definition/creation / outside of the addArgument function.
`validator` is a callable that verifies the argument. It can be user-specified, but there shall be pre-defined validators for integral ranges (takes a pair of integral) or file extensions (takes a container of std::string).


Wishlist from h-2:
* also support enums as TValue and offer a validator that accepts the enum labels as valid strings. This will be a little tricky to implement, but one could check how e.g. Cereal get string values from enum labels.
* the `input_file_validator` (and output_file_validator and directory...) shall check via http://en.cppreference.com/w/cpp/filesystem that the file/directory exists / is readable / writeable et cetera.

Display name of option in help_page:
Adding function display_type to print the type of the option in the help page. 
https://gist.github.com/rrahn/443bada256d2d93c172a9eb89752e7ea

Legal ways to specify flags (options without value; short):
```
Allowed:
-i
-fi (where f is another flag)
```

Legal ways to specify flags (options without value; long / GNU-style):
```
Allowed:
--iter

(not combinable)
```

Legal ways to specify options (short):
```
Allowed:
-i 5
-i5

Not allowed:
-i=5
-fi 5 (where f is flag)
-fi5  (where f is flag)
-fi=5 (where f is flag)
```

Legal ways to specify options (long format / GNU-style):
```
Allowed:
--iter 5
--iter=5

Not allowed:
--iter5
```

Questions:
  * rename option to parameter?
