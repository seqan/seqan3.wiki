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
   using member_host_t = typename seqan::Pointer_<host_t const>::Type;

   member_host_t host;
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

## Compile-time configuration

```cpp
template <typename t>
concept bool dp_settings_concept = requires
{
    typename t::algorithm_type;
    typename t::gaps_type;
    typename t::trace_type;
    typename t::band_type;

    typename t::output_format; 
}

template <typename exec_policy_t, typename seq1_t, typename seq2_t, typename dp_settings_t>
   requires is_execution_policy<exec_policy_t>::value &&
            container_concept<seq1_t> &&
            container_concept<seq2_t> &&
            dp_settings_concept<dp_settings_t>
inline auto 
align(exec_policy_t const & exec_policy,
      seq1_t const & seq1,
      seq2_t const & seq2,
      dp_settings_t const & settings)
{
   // delegate to corresponding functions.
   // depending on configuration we can return several different things, like the alignment and score or just the score or the trace matrix or what ever we want.
   return { ... };
}

template <typename exec_policy_t, typename seq1_t, typename seq2_t, typename configurator_t, typename callback_f>
   requires is_execution_policy<exec_policy_t>::value &&
            container_concept<seq1_t> &&
            container_concept<seq2_t>
inline void
align_and_then(exec_policy_t const & exec_policy,
               seq1_t const & seq1,
               seq2_t const & seq2,
               configurator_t const & config,
               callback_f && callback)
{
   // delegate to corresponding functions.
   // depending on configuration we can callback several different things, like the alignment and score or just the score or the trace matrix or what ever we want.
}
```

## Runtime configuration

The runtime configuration creates a chain of continuators to create a dp_settings object and delegate to the 
traits based interfaces.
Generic continuators can be designed as a lambda-continuator. 

```cpp
template <typename exec_policy_t, typename seq1_t, typename seq2_t, typename configurator_t>
   requires is_execution_policy<exec_policy_t>::value &&
            container_concept<seq1_t> &&
            container_concept<seq2_t>
inline auto 
align(exec_policy_t const & exec_policy,
      seq1_t const & seq1,
      seq2_t const & seq2,
      configurator_t const & config)
{
   // delegate to corresponding functions.
   // depending on configuration we can return several different things, like the alignment and score or just the score or the trace matrix or what ever we want.
   return { ... };
}

template <typename exec_policy_t, typename seq1_t, typename seq2_t, typename configurator_t, typename callback_f>
   requires is_execution_policy<exec_policy_t>::value &&
            container_concept<seq1_t> &&
            container_concept<seq2_t>
inline void
align_and_then(exec_policy_t const & exec_policy,
               seq1_t const & seq1,
               seq2_t const & seq2,
               configurator_t const & config,
               callback_f && callback)
{
   // delegate to corresponding functions.
   // depending on configuration we can callback several different things, like the alignment and score or just the score or the trace matrix or what ever we want.
}
```