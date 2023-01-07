Unity documentation about backface threshold:

> Unity’s occlusion uses a data size optimization which reduces unnecessary details by testing backfaces. The default value of 100 is robust and never removes backfaces from the dataset. A value of 5 would aggressively reduce the data based on locations with visible backfaces. The idea is that typically, valid camera positions would not normally see many backfaces - for example, the view of the underside of a terrain, or the view from within a solid object that you should not be able to reach. With a threshold lower than 100, Unity will remove these areas from the dataset entirely, thereby reducing the data size for the occlusion.

In the following graphs a value of 5 is compared to the default value of 100 to see how effective aggressively removing unnecessary data is in the used scene.

Because the dataset for the Occlusion Culling has less elements, the performance is expected to be slightly better because iterating the dataset would take less time (assuming anything was culled from the dataset).
