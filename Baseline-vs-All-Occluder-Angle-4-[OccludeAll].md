Separate Graph:
![image](https://user-images.githubusercontent.com/39087133/210876631-3473ee22-4c9a-407d-98a7-82ca10282f34.png)
top: Baseline [1442] | bottom: Everything Occludes [1442]

Combined Graph (scaled for better comparison):
![image](https://user-images.githubusercontent.com/39087133/211289565-bb311308-3f44-421d-8380-e3ab019bac04.png)
green: occlusion culling OFF | red: occlusion culling ON

### Analysis
Despite the peak at the beginning of the Occlude All image, the frame rate is the same.
This raises the question if the Occluder All is more efficient.

But the overlay graph reveals that the Baseline also has several smaller peaks of its own.
Which means the peaks are just unfortunate and the performance is basically the same.