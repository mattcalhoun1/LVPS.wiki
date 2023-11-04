# Summary
Within the context of LVPS, I define 0° as directly in front of the vehicle, -90° represents port (left) side, and 90° represents the starboard (right) side of the vehicle. -180° or 180° both represent the rear of the vehicle.

flowchart view of the algorithm

summary description

# Detecting Landmarks
how vision model does it

# Calculating Direction
This one is pretty straightforward and accurate

# Calculating Distance
distance estimation using trig, enhancement using lidar

# Fuzzy Trigonometry
At this point, we have a lot of measurements, with varying degrees of accuracy. Any distances between landmarks are known facts, based on our predefined map, which has concrete X,Y values for each one. Assuming the camera mounts have not been damaged, we can have high confidence in the vehicle-relative angle of each landmark (relative to the front of the vehicle), as reported by the object detection models. However, there are a couple of big problems. 

Let's assume we have found two landmarks, which we will call _LA_ and _LB_. Let's also assume the object detection model did correctly identify these landmarks (which isn't an entirely safe assumption, but we'll ignore that for now).


This wiki limits symbol representation a little bit, so for purposes of describing the calculations, I will use the following notation:
* **↑** A ray from the front of the vehicle, or 0°
* **∠↑_LA_** Angle between 0° and where _LA_ visually appears. If you draw a ray from the vehicle center to _LA_, this represents the angle between **↑** and the _LA_ ray you just imagined.
* **※** Represents the current X,Y coordinates of the center of the vehicle.
* Math people, feel free to pause and gag at this point...Ok, let's continue.

| Measurement | Confidence Level | Description |
| ----------- | ---------------- | ----------- |
| \|\| _LA_ - _LB_ \|\| | Very High | As defined on the map, we can calculate the exact distance between _LA_ and _LB_ |
| ∠↑_LA_ | High | As long as our camera view has not been altered in some way (vehicle bent/etc), we can be pretty confident on the measurement that tells us the degrees between the front of the vehicle and ↑_LA_. |
| ∠↑_LB_ | High | Again, we can be pretty confident in the degrees where _LB_ appears, relative to 0°. |
| \|\| **※** - _LA_ \|\| | Medium | Distance between vehicle center and _LA_. This measurement is based a few factors, mentioned in the distance section above. Since there is significant room for error in this measurement, we can only have Medium confidence. |
| \|\| **※** - _LB_ \|\| | Medium | Distance between vehicle center and _LB_. |

The missing pieces: what is the angle from 

We want to apply basic trigonometry to 

What we are trying to calculate at this point is _how 

We likely have 
We take sort of a divide and conquer approach to the calculations that need to be done.


* **Inaccuracy of object detection models. ** It is quite possible (even likely) that the information from the object detection models is not perfect. It probably made the boundary boxes a little to large or small, meaning the object will be reported as taller, shorter, wider, or more narrow than it actually appears in the image. As long as the _center_ of the object is good, the angle relative to the camera base is going to be a good reading. However, given that size is directly based on the bounding box height, that measurement is almost certainly incorrect. One technique I've played with for solving this size issue is making landmarks a combination of objects, such as a light pattern. If the light pattern is a series of vertical lights, and the height of the landmark is considered to be the distance between the center of the top light and bottom light, the height (in pixels) becomes quite accurate, even with the bounding boxes being too large or small. For that reason, light-based landmarks receive a higher priority within this set of calculations.

# LIDAR
Another distance pass is done (if configured), that attempts to collect LIDAR-based measurements, for each landmark where that is possible. A system configuration determines whether this LIDAR pass happens. Additionally, each landmark defined in the map has a setting indicating whether the landmark _should_ be visible to LIDAR. If so, the second pass checks the LIDAR data at the horizontal angle believed to currently contain the landmark (within .5 degrees either direction). If we get a LIDAR hit that seems reasonable, we substitute that LIDAR measurement for the visual-based distance, and boost the confidence value of that distance measurement (which will leave shrink the search space on that particular value when the _Length Finder_ algorithm takes over. 


# Length Finder - Genetic Search

Improving accuracy of the distance measurements, using a genetic search algorithm.
By this point, we have a known distance (landmark A -> landmark b) 

There is a lot of room for performance improvement in this particular area. While the genetic search algorithm does seem to work pretty well, it is very expensive, time-wise. A faster solution may be possible by making use of the __Fuzzy Circle__ techniques (Anand & Bharatraj). For now, I will leave that as a future optimization. 

# Extracting Coordinates and Heading

# References
Hurbans R. (2020). Evolutionary Algorithms.  In R. Hurbans, Grokking Artificial Intelligence Algorithms (pp. 91-135). _Manning_.

Anand C.J. & Bharatraj, J. (2018). Gaussian Qualitative Trigonometric Functions in a Fuzzy Circle. __Hindawi__, 10.1155/2018/8623465. https://doi.org/10.1155/2018/8623465
