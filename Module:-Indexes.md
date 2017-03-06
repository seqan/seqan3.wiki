* virtual_suffix_tree_concept
  * enhanced_suffix_array class
* virtual_suffix_trie_concept
  * suffix_array class
  * compressed_suffix_array class
  * rev_fm_index class
* virtual_prefix_tree_concept
* virtual_prefix_trie_concept
  * fm_index class

* virtual_suffix_trie_concept && virtual_prefix_trie_concept:
  * bidirectional_fm_index class

* hash_table_concept
  * q_gram_index

## virtual_suffix_trie_concept

```c++

template <typename T>
concept bool virtual_suffix_trie_concept (T t)
{
    t.root();
    requires virtual_suffix_trie_top_down_iterator_concept<decltype(t.root())>;


};

template <typename rev_fm_index_traits>
    requires rev_fm_index_traits_concept<rev_fm_index_traits>
class rev_fm_index
{
     using vector_type = sdsl::interleaved_vector;
     using int_type = uint32_t;

};

class my_fm : public rev_fm_index
{
     using int_type = uint16_t;
};
```

## open questions
* sdsl vs seqan3 namespace
* traits vs. inheritance
* complete concept example above
* which iterators do we want/need?