Separate Graph:
![image](https://user-images.githubusercontent.com/39087133/210875066-223a3d52-75c3-490c-bc73-f6635aa57203.png)
top: Baseline [1575] | bottom: Everything Occludes [1586]

Combined Graph (scaled for better comparison):
![image](https://user-images.githubusercontent.com/39087133/211286664-74612dd5-e00b-4f4e-bc27-e8f917c24f3e.png)
green: default | red: all occluder

### Analysis
The graphs are hard to compare because of the peak in the baseline graph, but the difference in frames is only 11 frames, which is negligible.


The peak is caused by `Semaphore.WaitForSignal` and `Gfx.WaitForPresentOnGfxThread`, which, simply put, means the main thread is waiting for the render thread.

However, the timeline shows an empty hole in the render thread, which is most likely a bug in the profiler as per [this forum post](https://forum.unity.com/threads/semaphore-waitforsignal-causing-performance-issues.824580/#post-5466114) which was later confirmed in [this post](https://forum.unity.com/threads/semaphore-waitforsignal-causing-performance-issues.824580/#post-5466114).

Timeline:
![image](https://user-images.githubusercontent.com/39087133/211288927-c8168d50-42eb-46a7-ac16-f59770c92cd1.png)

Looking at the frame count of  the individual graphs though, we can see that the difference is negligiable.
