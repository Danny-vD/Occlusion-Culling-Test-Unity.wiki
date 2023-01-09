In general it seems that adding ViewVolumes to a scene does _not_ increase performance.
In fact, in some cases it led to a severe performance drop.


Closer inspection of the worst sections reveals that in those sections the camera moves the most.
As a result, the camera also moves through several view volumes in those sections (with the current setup).

This led to the hypothesis that it might be better to have bigger view volumes, instead of moving the camera through several in a small amount of time.
Further analysis will have to prove how correct this is.

### Statistics
Section performance **loss**:


The difference in frame count is mentioned between brackets.

1. [490]
 has a big volume, maybe related?
 switches between multiple volumes.

2. [103]
Stationary camera

3. [366]
Switches between multiple longer volumes (the entire street is a view volume)

4. [-5] (negligible) didn't switch between any view volumes

5. [148]
Switches between multiple volumes

6. [141]
Stationary Camera

7. [359]
Switches between multiple medium sized volumes

8. [87] (barely any difference)
Stays within 1 volume

9. [64] (negligible)
Stays within 1 volume