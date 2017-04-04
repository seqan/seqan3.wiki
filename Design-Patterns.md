# CRTP Curiously Recurring Template Pattern

```cpp
template <typename derived_t>
struct streamable
{

};


template <template <typename ...> class ...crtp>
struct my_class : public crtp<my_class<crtp...>>...
{

};

```

* http://stevedewhurst.com/once_weakly/once-weakly20170328/once-weakly20170328.pdf

# Output parameters

http://foonathan.net/blog/2016/10/26/output-parameter.html
TODO: Write me.