Separate Graph:
![image](https://user-images.githubusercontent.com/39087133/210869154-2516b954-2897-46a0-a1d6-a5809f4f6895.png)
top: default [2263] | bottom: all occluder [2353]

Combined Graph (scaled for better comparison):
![image](https://user-images.githubusercontent.com/39087133/211254899-30068269-107d-4b18-804f-353da7195aaa.png)
green: default | red: all occluder

### Analysis
With a gain of 90 frames, it seems that marking everything as 'Occluder' performs slightly better in this section.
This could be caused because more objects are culled than in the baseline.