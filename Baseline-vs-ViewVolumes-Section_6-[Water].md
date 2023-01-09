Seperate Graph:
![Water](https://user-images.githubusercontent.com/39270373/210874477-345a7ae3-24a1-4deb-af69-5a66b658d480.png)
top: Baseline [408] | Bottom: View volumes [267]

Combined Graph:
![image](https://user-images.githubusercontent.com/39087133/211303386-8b53b3cf-8d63-48a5-b6be-9fb01c2cd620.png)
green: Baseline | Red: View Volumes

### Analysis
The graphs are hard to compare because of the 14ms peak in the ViewVolumes graph, the difference in frames is 141 frames, which is interesting.


The peak is caused by `Semaphore.WaitForSignal` and `Gfx.WaitForPresentOnGfxThread`, which, simply put, means the main thread is waiting for the render thread.

However, the timeline shows an empty hole in the render thread, which is most likely a bug in the profiler as per [this forum post](https://forum.unity.com/threads/semaphore-waitforsignal-causing-performance-issues.824580/#post-5466114) which was later confirmed in [this post](https://forum.unity.com/threads/semaphore-waitforsignal-causing-performance-issues.824580/#post-5466114).

Timeline:
![image](https://user-images.githubusercontent.com/39087133/211304237-83465884-45db-427d-8452-a08dc18bb383.png)

Judging by the frame count, it appears that the Baseline is performing slightly better (141 frames more).