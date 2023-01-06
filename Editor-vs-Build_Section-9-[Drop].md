Separate Graph:
![9_DropC](https://user-images.githubusercontent.com/106534414/206856975-e3e2d865-1a0e-44bd-bf55-65b450269157.png)
top: default [1238] | bottom: development build [2157]

Combined Graph (scaled for better comparison):
![9_DropO](https://user-images.githubusercontent.com/106534414/206856979-289e4878-60e5-4067-a4a5-6adf2d23fa6f.png)
green: default | red: development build

### Analysis
The graphs are almost identical except that the Development Build has lower frame time, there is nothing remarkable about these graphs.
The peak for the development build seems shorter because the graph is slightly offset because the graph is shifted compared to the editor graph.


N.B. the shift is caused by the Development Build graph having a lot more frames than the Editor graph, the profiler can only show the last 2000 frames which causes the shift.