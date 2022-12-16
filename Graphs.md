In the next couple sections I will explain various ways of setup for occlusion culling and show the graphs for each section.
These graphs can then be compared against eachother to see when occlusion culling is the most (in)efficient.

The sections will show a 'seperate graph' where the OFF and ON graphs are displayed seperately and a 'combined graph' where the OFF and ON graph are scaled in such a way that comparisons are easier to make and laid on top of eachother.

For the 'seperate graph', the amount of frames that the graph represents is mentioned in square brackets `[ ]`, this gives a good indication for how performant that setup was: the more frames, the less time per frame and thus more performant.


***

### Good to know
A nice thing about the combined graph is that you can see in one glance whether occlusion culling is effective or not:

If the green colour is the topmost colour, then occlusion culling is effective, because the OFF graph has a longer frame time.

If the red colour is the topmost colour, then occlusion culling is not effective, because the ON graph has a longer frame time.

***

### A note about the Unity profiler
The profiler can only show between 300 and 2000 frames in a single graph (with no option to pan between the data)
Because of this, any section that has less than 300 or more than 2000 frames in the graph will have a slightly shifted graph when compared to another graph that is within these limits.

A graph with less than 300 frames will have a whitespace on the left of the graph (this will be edited out in further sections by scaling the graph)

A graph with more than 2000 frames will show only the last 2000 frames, any frames before that will not be shown.