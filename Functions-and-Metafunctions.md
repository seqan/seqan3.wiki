# Preface

We distinguish between
  * Functions
    * **member functions** of a class or struct, also called methods
    * **free functions** in the scope of namespace (not class/struct), also called global functions
  * Metafunctions
    * **value metafunctions** are functions or other constructs that return a value at compile time
    * **type metafunctions** are constructs that return a type

# Functions

## Function arguments and return types

Basics:
  * in-parameters are parameters that are only read from in the function
    1. shall be `type variable` (copy) if you want a copy inside function
    2. shall be `type const variable` for small builtins, i.e. mainly arithmetic types
    3. shall be `type const & variable` for specific class types
    4. shall be `type const && variable` for parameters with type deduction (templated parameters)
    5. shall be `type const & /**/` for type-only parameters / tags
  * in-out-parameters are parameters that are both read from, and written to
    * shall be `&` in all cases
  * out-parameters are parameters that are only written to
    * shall be return values (if multiple return values, put them in `std::tuple<>`)
    * in case you need to specialize over the type of the out-parameter, treat it as in-out

Reasons:
  * in-parameters:
    1. If you plan on copying the argument inside your function, you should instead copy it in the signature, because this enables usage of the move-constructor, saving the copy operation if the function is passed a temporary. It also eases writing exception-safe code. [See also the [copy and swap idiom](http://stackoverflow.com/a/3279616)]
    2. The specified types are smaller than references.
    3. Don't copy, since you don't have to; use `const` protection, because you can.
    4. Since the type before the `&&` is subject to type deduction, the type is not an [rvalue reference](http://en.cppreference.com/w/cpp/language/reference#Rvalue_references), but a [forwarding reference](http://en.cppreference.com/w/cpp/language/reference#Forwarding_references). This implies that it can resolve to `&`, `&&` and also `const &` so it is more generic than only `const &`. This is especially important for objects that are not `const`-iterable like certain ranges.
    5. If you are not going to use an argument's value, omit the variable to enable compiler optimization.
  * out-parameters
    1. Since C++17 there is guaranteed copy elision on return values so we don't need to worry about it and just return. There are also so called structured bindings to easily access the return values.

## Function argument order

## Function templates

TODO constrain as strongly as possible

## Member functions

TODO?

## Free functions

TODO?

# Metafunctions

## Value metafunctions

TODO

## Type metafunctions

TODO