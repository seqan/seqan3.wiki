**In general  follow the CppCoreGuidelines!** 

These are some concrete adaptions to SeqAn and might sometimes deviate slightly.


# Function parameters

## In parameter shall be `const &`

In-Parameters shall be passed as `T const &` except if they are POD, in which case you may use`T const`.

### There is one exception!

If you need to copy an in-parameter inside your function, instead do this in the parameter construction so you don't needlessly copy temporaries:

This always involves a copy:
```c++
void (T const & in)
{
  T myCopy{in};
  myCopy.foo = 7;
  // ...
}
```

This otoh might use the move-constructor of T to prevent a copy:
```c++
void (T in)
{
  in.foo = 3;
  // ...
}
```
## In-out parameters shall be `&`

In-Parameters shall be passed as `T &` except if they are POD, in which case you may use`T`.

## Out parameters shall be return values

**This is a big difference to SeqAn2!**

SeqAn2:
```c++
void foobar(T & out1, T2 & out2, T3 & inOut, T4 const & in, TTag const & /**/)
{
  // ...
}

// ...

T out;
T2 out2;
foobar(out, out2, ...);
```

SeqAn3:
```c++
auto foobar(T3 & inOut, T4 const & in, TTag const & /**/)
{
  T out1;
  T2 out2;

  // ...

  return { out1, out2 };
}

// ...

T out;
T2 out2;
std::tie(out, out2) = foobar( ...);

// ... OR via structured bindings:
auto [out, out2] = foobar( ...);
```

This is now possible because we have "named return value optimization" (NRVO) or "guaranteed copy elision" of return values with C++17.


# Every function shall guarantee and be documented in regard to

**Thread-Safety**

1. not thread-safe or unknown
2. re-entrant (safe if called with different parameters)
3. thread-safe (always safe)

Every function starts with 1., but should at least guarantee 2.

**Exception-Safety**

Safety-Guarantee

1. none or unknown
2. basic (invariants of the component are preserved, and no resources are leaked)
3. strong (if an exception is thrown there are no effects)
2. no-throw (the code will never ever throw)

Every function starts with 1., but should at least guarantee 2.