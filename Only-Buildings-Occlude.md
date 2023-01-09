In this setup only buildings can occlude other objects (for the purposes of occlusion culling) and everything can be occluded.

This is setup according to the following rules (in order):

Occludees are:

* Props ('prop' in the name)
* Environment ('env' in the name)
* 'FireEscape'
* 'Roof Access'
* 'City Hall'
* 'OfficeSquare Base' (and the glass)
* 'Shop' (and the glass)
* 'Octagon Base' (and the glass)
* 'OfficeRound' (and the glass)

Occluders are:

* Anything that is not an occludee AND is active in the scene AND does not have 'veh' in the name


![image](https://user-images.githubusercontent.com/39087133/208084491-1b12c610-4a44-4ef4-8aa9-27b60ce70602.png)
[-static=16 and active=true and is:child and -veh]

* any model that uses mesh 'SM_Bld_Shop_06.fbx'


![image](https://user-images.githubusercontent.com/39087133/208085159-71018f8d-7063-4c1a-8e84-c258e7506e20.png)
[h: #Mesh="Assets/ExternalAssets/PolygonCity/Models/SM_Bld_Shop_06.fbx"]

And lastly:
* All occluders are added as occludees

### Why do some buildings not occlude?
These buildings have a transparent element in them, in the case of the offices and shops these are glass windows.
But the city hall has open areas between the building and the pillars. Marking these buildings as 'Occluder' would mean that it is possible that some parts of the scene are culled despite that you would be able to see them through the transparent/open areas.