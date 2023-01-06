Separate Graph:
![7_Block2C](https://user-images.githubusercontent.com/106534414/206856934-cbde35f5-952c-45c3-9cc9-cdcba2345d7d.png)
top: default [3220] | bottom: development build [4560]

Combined Graph (scaled for better comparison):
![7_Block2O](https://user-images.githubusercontent.com/106534414/206856948-3c87fb0c-0eaf-4979-93b8-060334b3782f.png)
green: default | red: development build

### Analysis
The graphs are almost identical.
while the overlay graph may suggest that the editor performed better in this section, if we look at the frame count of the graphs (noted between brackets in the subtext of the 'seperate graph'), we can see that the development build performed a lot better. The illusion is caused by the shift in the graph.

N.B. the shift is caused by the Development Build graph having a lot more frames than the Editor graph, the profiler can only show the last 2000 frames which causes the shift.