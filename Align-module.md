proposed interface

```c++
inline void align(AlignRowConcept & vTarget, AlignRowConcept & hTarget, ContainerConcept const & vSource,  ContainerConcept const & hSource, ScoringConcept const & score);
inline void align(Container<AlignRow>Concept & vTargets, Container<AlignRow>Concept & hTarget, ContainerOfContainerConcept const & vSources,  ContainerOfContainerConcept const & hSources, ScoringConcept const & score);
```