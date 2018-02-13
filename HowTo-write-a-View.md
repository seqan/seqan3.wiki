# Introduction

What is commonly referred to as a view, consists of multiple entities:

  1. the actual class (template) that meets the requirements of `view_concept` and at least also `input_range_concept`; by convention of the range-v3 it is called `view_foo` for the view called "foo"
  2. a generator class that overloads the `()` and `|` operators that facilitate the "piping" capabilities and *return an instance of 1.*; by convention of range-v3 it is called `foo_fn`
  3. an instance of the generator class that is the only actual user-facing part of the view; by convention of range-v3 it is called `foo`, in the namespace `view`, i.e. `view::foo`

If the view you are creating is just a combination of existing views, you may not need to implement 1. or even 2. We will cover an example below.

# The `add_constant` view

We want to create a view, that works on input ranges of `uint64_t` and always adds the number `42`, i.e. we want the following to work:

```cpp
int main()
{
    std::vector<uint64_t> in{1, 4, 6, 89, 56, 45, 7};

    for (auto && i : in | view::add_constant)
        std::cout << i << ' ';
    std::cout << '\n'; // should print: 43 47 64 131 98 87 49

    // combine it with other views:
//    for (auto && i : in | view::add_constant | ranges::view::reverse)
//        std::cout << i << ' ';
//    std::cout << '\n'; // should print: 49 87 98 131 48 46 43
}
```

We will first develop a full solution and then see how we can use existing ranges to simplify this.

*  [[The full solution|HowTo-write-a-View-add-constant_full]] with an implementation of `view_add_constant`, `add_constant_fn` and `view::add_constant`
*  [[A smaller solution|HowTo-write-a-View-add-constant_smaller]] with an implementation of `view_add_constant` and `add_constant_fn` omitted.

# The `add_number` view

Now, we will do the same as above, but this time our view will take a variable that is to be added (it could be a number other than 42, but it isn't of course):

```cpp
int main()
{
    std::vector<uint64_t> in{1, 4, 6, 89, 56, 45, 7};

    for (auto && i : in | view::add_number(42))
        std::cout << i << ' ';
    std::cout << '\n'; // should print: 43 47 64 131 98 87 49

    // combine it with other views:
//    for (auto && i : in | view::add_number(42) | ranges::view::reverse)
//        std::cout << i << ' ';
//    std::cout << '\n'; // should print: 49 87 98 131 48 46 43
}
```

Again, we will first develop a full solution and then see how we can use existing ranges to simplify this.

*  [[The full solution|HowTo-write-a-View-add-number_full]] with an implementation of `view_add_number`, `add_number_fn` and `view::add_number`
*  [[A smaller solution|HowTo-write-a-View-add-number_smaller]] with an implementation of `view_add_number` omitted, but not as minimal as before (we need `add_number_fn`).