### Alignment Graph

<img src="http://docs.seqan.de/seqan/1.3/alignmentGraph.png">

based on Lemon Graph library

### Design
```c++
class alignment_graph
{
    using fragment_type = std::tuple<unsigned, unsigned, unsigned>;
    //                               seq_id    offset    length

    lemon::ListDigraph graph;
    lemon::ListDigraph::ArcMap<double> weights;
    TSequenceContainer & sequences;
    std::vector<fragment_type> fragments;
}
```
