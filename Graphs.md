In the next couple sections I will explain various ways of setup for occlusion culling and show the graphs for each section.
These graphs can then be compared against eachother to see when occlusion culling is the most (in)efficient.

The sections will show a 'seperate graph' where the OFF and ON graphs are displayed seperately and a 'combined graph' where the OFF and ON graph are scaled in such a way that comparisons are easier to make and laid on top of eachother.

A nice thing about the combined graph is that you can see in one glance whether occlusion culling is effective or not:
If the green colour is the topmost colour, then occlusion culling is effective, because the OFF graph has a longer frame time.

If the red colour is the topmost colour, then occlusion culling is not effective, because the ON graph has a longer frame time.