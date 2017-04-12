# Preface

We distinguish between
  * Functions
    * **member functions** of a class or struct, also called methods
    * **free functions** in the scope of namespace (not class/struct), also called global functions
  * Metafunctions
    * **value metafunctions** are functions or other constructs that return a value at compile time
    * **type metafunctions** are constructs that return a type

# Functions

**First read the Chapter on  [Functions in the CoreGuidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions)!**


## Function arguments and return types

Basics:
  * in-parameters are parameters that are only read from in the function
    1. shall be `type variable` (copy) if you want a copy inside function
    2. shall be `type const variable` for small builtins, i.e. mainly arithmetic types
    3. shall be `type const & variable` for specific class types
    4. shall be `type && variable` for parameters with type deduction (templated parameters)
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

## Function argument number and order

Number of arguments:
  * should be ≤ 5
  * use ranges instead of individual begin + end iterators (if applicable)
  * use `std::pair`s and `std::tuple`s instead of individual value parameters (if applicable)
  * use traits instead of individual type parameters (if applicable)

There is no strict policy on the order of arguments (e.g. "output before input"), use the following guideline:

  1. "data arguments" (e.g. a string that is being processed)
     * "input data arguments" come before "output data arguments" (but often the latter are return values anyway)
  2. "option arguments" (e.g. how the string shall be processed)
  3. type-only "option arguments" (e.g. tags or traits)

Also keep in mind that if you want to default some parameters, they need to be at the end. Execution policies are a special case and always come first.

**Design your function signature so that there aren't too many possible interfaces**, ideally 1-2, but not more than 3-5 (with and without defaults).

## Function templates

  1. always constrain your template parameters!
  2. choose the least-constrained concept that works for your algorithm
  3. but enforce all the requirements that you actually have!
  4. use forwarding reference `&&` instead of `const &`, also for read only parameters (see above)

Examples for 2.:
  * do not require a `container_concept` if a `forward_range_concept` is sufficient
  * do not require a `random_access_sequence_concept` if a `sequence_concept` is sufficient

Examples for 3.:
  * if you do require random access, make sure that you include the corresponding requirements!

## Member functions

TODO?

## Free functions

TODO?

# Metafunctions

## Value metafunctions

There are different ways to implement value metafunctions in C++:

  1. `struct` templates with `enum` definitions
  2. `struct` templates with `static const` or `static constexpr` data members
  3. free `constexpr` functions (only meta if evaluated in `constexpr` context)
  4. global `constexpr` variable templates

In SeqAn3 we use the style of the STL which is:
  * a (possibly constrained) `struct` template with `static constexpr` `value` member; **and**
  * a shortcut of the same name, suffixed with `_v` as a `constexpr` variable template

Example:

```c++
template <typename alphabet_type>
    requires detail::internal_alphabet_concept<alphabet_type>
struct alphabet_size
{
    static constexpr underlying_integral_t<alphabet_type> value = alphabet_type::value_size;
};

template <typename alphabet_type>
constexpr underlying_integral_t<alphabet_type> alphabet_size_v = alphabet_size<alphabet_type>::value;
```

*Note that internally, you may of course use `constexpr` functions or other forms of metaprogramming, but the public interfaces shall be as specified here.*

## Type metafunctions

There are different ways to implement type metafunctions in C++:

  1. `struct` templates with `typedef` or `using` declarations
  2. global templatized `using` declarations
  3. calling `decltype()` on (`constexpr`) functions

In SeqAn3 we use the style of the STL which is:
  * a (possibly constrained) `struct` template with a local `type` alias; **and**
  * a global shortcut of the same name, suffixed with `_t` as a templatized using declaration

Example:

```c++
template <typename alphabet_type>
    requires detail::internal_alphabet_concept<alphabet_type>
struct underlying_integral
{
    using type = typename alphabet_type::integral_type;
};

template <typename alphabet_type>
using underlying_integral_t = typename underlying_integral<alphabet_type>::type;
```

### Specializing type metafunctions

There are different ways to specialize type metafunctions:
  * [→partial template specialization](http://en.cppreference.com/w/cpp/language/partial_specialization)
  * stronger constraints

The first case is especially handy for template subclassing, but it has the drawback that it does not work if regular inheritance is used (which is now more often the case because we rely on concepts in other places):

```c++
template <typename type>
struct is_foo : std::false_type
{};

template <typename ...>
struct is_foo<foo_impl<...>> : std::true_type
{};
//is_foo<foo_impl<int>> == true_type

template <typename t>
struct my_type : foo_impl<t>
{
//...
};
//is_foo<my_type<int>> == false_type
```

This desired behaviour can be achieved with a `template template` and constraints:
```c++
template <typename type>
struct is_foo : std::false_type
{};

template <template <typename...> type, typename ...types>
    requires std::is_base_of_v<foo_impl<types...>, type<types...>>
struct is_foo<type<types...>> : std::true_type
{};
//is_foo<foo_impl<int>> == true_type

template <typename t>
struct my_type : foo_impl<t>
{
//...
};

//is_foo<my_type<int>> == true_type
```
