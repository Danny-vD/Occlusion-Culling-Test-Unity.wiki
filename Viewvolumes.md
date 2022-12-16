Unity has a component called an '[Occlusion Area](https://docs.unity3d.com/Manual/class-OcclusionArea.html)', these can be used to define a volume where the camera will most likely be during runtime. If the camera is within one of these volumes, occlusion culling will have a higher precision.

Excerpt from Unity documentation:
> Use the Occlusion Area component to define View Volumes in the occlusion culling
>  system. View Volumes are areas of the Scene
>  where the Camera
>  is likely to be located at runtime. At bake time, Unity generates higher precision data within View Volumes. At runtime, Unity performs higher precision calculations when the Camera’s position is within a View Volume.

> If you have not defined any View Volumes in your Scene, Unity creates a View Volume at bake time that contains all Scene geometry that is marked as Occluder Static or Occludee Static. This can lead to unnecessarily large data size, slow bake times and resource-intensive runtime calculations in large or complex Scenes. To avoid this, place Occlusion Areas in your Scene to define View Volumes for the areas where the Camera is likely to be.


In this setup, view volumes are set up for the entire path of the flythrough animation, the camera is always within a view volume.