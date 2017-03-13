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

   {}
};
```
Concrete implementation:

_Array Gaps_

```cpp
template <typename host_type, typename gap_traits = default_gap_traits<typename host_type::value_type>>
class array_gap_sequence
{
public:
protected:
private:
};
```

_Anchor Gaps_

```cpp
```cpp
template <typename host_type, typename gap_traits = default_gap_traits<typename host_type::value_type>>
class anchor_gap_sequence
{
public:
protected:
private:
};

```

## Alignment View

```cpp

template <typename ...gap_types>
    requires (gap_sequence_concept<gap_types> && ...)
class alignment_view 
{
public:
  	
  
protected:
     std::tuple<gap_types...>  data;
};```

# Alignment Algorithms

New interface:

```cpp
template <typename exec_policy, typename seq1_type, typename seq2_type, >


```

## Compile-time configuration

## Runtime configuration
