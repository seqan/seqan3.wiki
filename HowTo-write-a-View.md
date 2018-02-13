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

    for (auto && i : in | view::add_number)
        std::cout << i << ' ';
    std::cout << '\n';
    // should print: 43 47 64 131 98 87 49
}
```

We will first develop a full solution and then see how we can use existing ranges to simplify this.

*  [[The full solution|HowTo-write-a-View-add-constant_full]] with an implementation of `view_add_constant`, `add_constant_fn` and `view::add_constant`
*  [[A smaller solution|HowTo-write-a-View-add-constant_medium]] with an implementation of `add_constant_fn` and `view::add_constant`
*  [[A minimal solution|HowTo-write-a-View-add-constant_small]] with only an implementation of `view::add_constant`




# The `add_number` view




```cpp
#include <range/v3/all.hpp>
#include <iostream>

template <typename irng_t>
    requires /*input_range_concept<irng_t> &&*/
             std::is_same_v<std::decay_t<ranges::range_reference_t<irng_t>>, uint64_t>
class view_add_number
{
private:
    /* data members == "the state" */
    struct data_members_t
    {
        irng_t const & irange;
        uint64_t const the_number;
    };
    std::shared_ptr<data_members_t> data_members;

    /* the iterator type */
    struct iterator_t : ranges::iterator_t<irng_t const>
    {
        uint64_t const the_number;

        using base = ranges::iterator_t<irng_t const>;

        iterator_t(base const & b, uint64_t const n) : base{b}, the_number{n} {}

        uint64_t operator*() const
        {
            return *static_cast<base>(*this) + the_number;
        }
    };

public:
    /* member type definitions */
    using reference         = uint64_t;
    using const_reference   = uint64_t;
    using value_type        = uint64_t;

    using iterator          = iterator_t;
    using const_iterator    = iterator_t;

    using size_type         = ranges::size_type_t<irng_t>;
    using difference_type   = ranges::difference_type_t<irng_t>;

    /* constructors and deconstructors */
    view_add_number() = default;
    constexpr view_add_number(view_add_number const & rhs) = default;
    constexpr view_add_number(view_add_number && rhs) = default;
    constexpr view_add_number & operator=(view_add_number const & rhs) = default;
    constexpr view_add_number & operator=(view_add_number && rhs) = default;
    ~view_add_number() = default;

    view_add_number(irng_t irange, uint64_t const number)
        : data_members{new data_members_t{irange, number}}
    {}

    /* begin and end */
    iterator begin() const
    {
        return {std::cbegin(data_members->irange), data_members->the_number};
    }
    iterator cbegin() const
    {
        return begin();
    }

    iterator end() const
    {
        return {std::cend(data_members->irange), data_members->the_number};
    }

    iterator cend() const
    {
        return end();
    }
};



struct add_number_fn
{
    template <typename irng_t>
        requires /*input_range_concept<irng_t> &&*/
                std::is_same_v<std::decay_t<ranges::range_reference_t<irng_t>>, uint64_t>
    auto operator()(irng_t && irange, uint64_t const the_number) const
    {
        return view_add_number{irange, the_number};
    }

    auto operator()(uint64_t const the_number)
    {
        std::bind(add_number_fn(), std::placeholders::_1, the_number);
    }

    template <typename irng_t>
        requires /*input_range_concept<irng_t> &&*/
                std::is_same_v<std::decay_t<ranges::range_reference_t<irng_t>>, uint64_t>
    friend auto operator|(irng_t && irange, decltype(std::bind(add_number_fn(),
                                                               std::placeholders::_1,
                                                               uint64_t{1})) const & bound_view)
    {
        bound_view(std::forward<irng_t>(irange));
    }

};

// add_number_fn const add_number;

int main()
{
    std::vector<uint64_t> in{1, 4, 6, 89, 56, 45, 7};

    view_add_number v{in, 7};

    for (auto && i : v)
        std::cout << i << ' ';
    std::cout << '\n';

}
```
