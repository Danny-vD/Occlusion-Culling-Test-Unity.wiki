Separate Graph:
![1_StartC](https://user-images.githubusercontent.com/106534414/205966282-2b2bf0d8-9304-4239-8d96-dfdd8f477208.png)
top: occlusion culling OFF [2418] | bottom: occlusion culling ON [3282]

Combined Graph (scaled for better comparison):
![1_StartO](https://user-images.githubusercontent.com/106534414/205966300-8552c9fb-c8b6-410f-bb9b-b4a321ea8c03.png)
green: occlusion culling OFF | red: occlusion culling ON

### Graph Details
[0% - 33.3%] While overlooking the city, there is an neglegiable amount of occlusion but this quickly increases as the camera moves down; the entire city is in view.

[33.3% - 66.6%] while moving down the street, the camera is almost completely occluded while the entire city is in view.

[66.6%] As the camera reaches the corner, the buildings in the background can be seen but most of the city is occluded; the entire city is in view.

[66.6% - 100%] While looking at the water and the construction site, the camera is not occluded at all and there are very few objects in view as the camera is mostly looking away from the city.