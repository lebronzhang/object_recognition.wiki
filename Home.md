### Introduction
There is a tutorial about object recognition with PCL,

http://www.pointclouds.org/documentation/tutorials/correspondence_grouping.php

I followed with this tutorial and changed it to adjust for RealSense camera. It has a very good result with its provided sample pcd file, but poor effect for camera captured real scene object recognition both in speed and accuracy. Besides, the user has to manually adjust the parameter settings to adjust for new scene.

Two weeks ago, I found this,

https://www.youtube.com/watch?v=PwW22QFRz0A

It is a video called "3d Object recognition using PCL, a kinect and PpfEstimator". In the video, it seems have a good object recognition effect for camera captured real scene object recognition. Its source code is in the Github,

https://github.com/giacomodabisias/object_recognition

Therefore, I looked into it and brought its core algorithms to this project, including following aspect:

1. Delete the main plane to reduce the number of points in the scene point cloud;
2. Filter the scene using the mean model color calculated before;
3. Remove outliers from the scene to avoid sparse points;
4. Use Point Pair Feature Estimator (Ppfe) and Iterative Closest Point (ICP) for object recognition.

Then, I tested the added algorithms. It indeed has a better performance over the original recognition method both in speed and accuracy, but also, it has some disadvantages, like:

1. Always thought there is one target model in the scene no matter if it exists;
1. Still cannot reach real time object recognition effect, the speed is related to the filtered points number of the scene, when scene is simple and the target model's color is different from the environment (small amount of points), it could reach around 20 fps; When the scene is complex, it is around 2 fps.


