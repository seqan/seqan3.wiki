### Alignment Graph

<img src="http://docs.seqan.de/seqan/1.3/alignmentGraph.png">

based on Lemon Graph library

### Design
```c++
class alignment_graph
{
    lemon::Digraph graph                          // the graph
    lemon::EdgeMap weights                        // edge weights
    TSequenceContainer const & seq                // underlying sequences
    std::tuple<unsigned, unsigned, unsigned> frag // fragments 
    //         seq_id,   offset,   length
}
```

also a Guide tree, BFS search and number of components can be obtained with Lemon