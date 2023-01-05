# INVALID
There was a problem while setting up the scene that went unnoticed until recently

While everything is supposed to be marked as 'occluder', most of the skyscrapers are not.

## Update
The problem has been fixed since, but the graphs need to be updated.

***
This setup sets every object in the scene (with an exception for camera and lights) as an 'occluder' for the purposes of occlusion culling.
The idea behind this setup is to see how much the difference is between [really taking the time to setup occluders/ocludees](https://github.com/Danny-vD/Occlusion-Culling-Test-Unity/wiki/Only-Buildings-Occlude) or just simply setting everything as occluder.