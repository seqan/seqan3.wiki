# General style

* if not otherwise stated, as in SeqAn2
* `snake_case` instead of CamelCase
* publicly documented structs, classes and concepts begin with a capital letter, everything else in lower
* trait types shall end with `_traits`, e.g. `Align_file_out_default_traits`
* concepts shall end with `_concept`, e.g. `Virtual_suffix_tree_concept`
* template type parameters and publicly documented member type aliases shall end in `_type`

```c++
template <typename member_type>
    requires Integral_concept<member_type>
struct Foo
{
    member_type member{3};
};
```