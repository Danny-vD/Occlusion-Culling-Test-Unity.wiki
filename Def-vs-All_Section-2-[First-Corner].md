Separate Graph:
![image](https://user-images.githubusercontent.com/39087133/210868509-dd10f2b7-f0ef-4c22-8c7f-c2df21fa966e.png)
top: default [344] | bottom: all occluder [355]

Combined Graph (scaled for better comparison):
![image](https://user-images.githubusercontent.com/39087133/211217840-2707f0da-b756-4fe1-8d5f-146c08da5014.png)
green: default | red: all occluder

### Analysis
The graphs are almost identical (only 11 frame difference) except for a 8ms peak in the bottom graph (see explanation below)

Further analysis reveals the peak is caused by `Gfx.WaitForPresentOnGfxThread`

from [Unity forums](https://forum.unity.com/threads/profiler-gfx-waitforpresent-and-editorloop-too-high-with-vsync-off.620854/) <Feb 20, 2019>:
> As for GFX.WaitForPresent, here is an excerpt of some upcoming change to the documentation around this often confusing topic:

> **WaitForTargetFPS**: Time spent waiting for the targeted FPS specified by [Application.targetFrameRate](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/Application-targetFrameRate.html). The Editor doesn’t VSync on the GPU and instead also uses WaitForTargetFPS to simulate the delay for VSync.

> **Gfx.ProcessCommands**: This sample on the render thread encompasses all processing of the Rendering commands on the render thread. Some of that time might be spend waiting for VSync or new commands from the main thread, which can be seen from it’s child sample Gfx.WaitForPresent.

> **Gfx.WaitForCommands**: This sample indicates that the render thread is ready for new commands and might indicate a bottle neck on the main thread.

> **Gfx.PresentFrame**: This render thread sample is time spend waiting for the GPU to render and present the frame, which might include waiting for VSync.

> **Gfx.WaitForPresent**: When the main thread is ready to start rendering the next frame, but the render thread has not finished waiting on the GPU to Present the frame. This might indicate that your game is GPU bound. Look at the Timeline view to see if the render thread is simultaneously spending time in Gfx.PresentFrame. If the render thread is still spending time in Camera.Render, your game is CPU bound and e.g. spending to much time sending draw calls/textures to the GPU.

So to summarize: if the timeline reveals that we're waiting on `Gfx.PresentFrame` then we are waiting on the GPU.
But if the timeline reveals that we are waiting for `Camera.Render`, then we are spending too much time on sending draw calls to the CPU

Timeline for the respective frame:
![image](https://user-images.githubusercontent.com/39087133/211219186-a6af9591-d621-4c90-8548-7ef96b2ea878.png)

We can see that the render thread is working on (among others) Camera.Render, therefore it is spending too much time sending draw calls to the CPU.

### Preliminary Conclusion
It would seem that the peak just happened at an unfortunate time with nothing indicating it was directly caused by the difference in Occlusion Culling setup.

Therefore it seems that it is safe to say that the difference in setup has little to no effect in this section.