For the environment I used the [demo scene of the low-poly city pack from the synty store](https://syntystore.com/products/polygon-city-pack) because this scene allows for some interesting angles for the camera to test occlussion culling performance.

I created a flythrough animation and save profiler data to a file at certain points during the animation.

There are 9 of these points in total (and therefore 9 graphs per flythrough). The imagine below tries to illustrate the path of the camera and the respective sections (with their name) for which a graph was generated.

The 9 sections will be described in detail in the next pages.

![CameraPath](https://user-images.githubusercontent.com/39087133/202697371-9e047c9d-6a4d-41b3-b375-b3382b19520e.png)

## Why split the scene into 9 different sections?
Unitys Profiler can only show up to 2000 frames at once (with a minimum of 300).
Because of the simplicity of the setup this limit is quickly reached, therefore I split up the scene into several smaller sections that each record profiler data.

This way we can have data for the entirety of the scene without having to compensate on the amount of data gathered.