# Module Structure

```
align/impl/...                 // The core implementation of the alignment code, which is not prevent.

align/view/...                 // Data structures and utility functions to represent and work with alignments.

align/algorithm/...            // Defining the public API for calling the standard alignment algorithms.

align/supp/extend/...          

align/supp/split/...

align/supp/banded_chain/...
```

# Alignment Representation

In SeqAn 2.x we have several possibilities to represent an alignment. The most unpractical on is the `Align` object, which assembles an alignment of 

## Gap Sequence

```cpp
template <typename t>
concept concept gap_sequence_concept(t g)
{
   t::iterator;
   t::const_iterator;
   t::gap_type;
   t::value_type;
   
   // Utility.
   t::gap_symbol;   // static constexpr variable to choose the gap symbol.

   // Element access
   { g[] const; } -> typename t::gap_type;

   // Manipulation
   { g.insert_gap(0)    } -> bool;
   { g.insert_gap(0, 4) } -> bool;
   { g.remove_gap(0)    } -> bool; 
   { g.remove_gap(0, 2) } -> bool;
};
```
Concrete implementation:

_Array Gaps_

```cpp
template <typename host_t, typename gap_traits = default_gap_traits<typename host_t::value_type>>
class array_gap_sequence
{
public:
protected:
private:
   // We can represent a gap_sequence over a view, which might be an rvalue.
   using pointer_host_t = typename seqan::Pointer_<host_t const>::Type;

   pointer_host_t source;
};
```

_Anchor Gaps_

```cpp
template <typename host_t, typename gap_traits = default_gap_traits<typename host_t::value_type>>
class anchor_gap_sequence
{
public:
protected:
private:
};

```

## Alignment View

```cpp

template <typename ...gap_ts>
    requires (gap_sequence_concept<gap_ts> && ...)
class alignment_view 
{
public:
   

    // display
    template <typename stream_t>
    stream_t & operator<<(stream_t && stream);
  
protected:
     std::tuple<gap_ts...>  data;
};
```


What else do we want to do with the alignment view?
Utility functions:

* merge two alignment views. How?

# Alignment Algorithms

New interface:

```cpp
template <typename exec_policy, typename seq1_type, typename seq2_type, >


```

## Compile-time configuration

## Runtime configuration