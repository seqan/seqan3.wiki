proposed interface

```c++
inline void align(AlignConcept & target, ContainerConcept const & vSource,  ContainerConcept const & hSource, ScoringConcept const & score);
inline void align(AlignConcept & target, ContainerOfContainerConcept const & vSources,  ContainerOfContainerConcept const & hSources, ScoringConcept const & score);
```