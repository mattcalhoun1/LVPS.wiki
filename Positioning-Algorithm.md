# Summary
Going from a map and some images to a set of coordinates and heading is quite a task. Several math and computer science techniques are combined to produce a reasonable position estimate, and the process is described on this page. It is important to note that within the context of LVPS, I define 0° as directly in front of the vehicle, -90° represents port (left) side, and 90° represents the starboard (right) side of the vehicle. -180° or 180° both represent the rear of the vehicle. A flowchart of the entire process can be viewed [here](https://raw.githubusercontent.com/mattcalhoun1/LVPS/main/illustrations/LVPS_Algorithm_3x.jpg).
| Vehicle Relative Heading | Map Relative Heading |
| ------------------------ | -------------------- |
| ![Vehicle Relative](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/vehicle_relative.png) | ![Map Relative](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/map_relative.png) |

# Detecting Landmarks
On the map, some known landmarks are identified. The information for each landmark includes the X,Y coordinates, size, pattern (if lights), which object detection model will find it, and what it will be identified as by that model. More information about the models can be found on the [models page](https://github.com/mattcalhoun1/LVPS/wiki/Object-Detection-Models). There may be as few as 2 landmarks, or many more. The coordinates given to these landmarks are the basis of _all_ coordinates for the plane. The landmarks can be outside the boundaries, within, or any combination. They can be from a single object detection model or from multiple. There is slightly different landmark detection logic for different model types, but the base class for landmark detection can be found [here](https://github.com/mattcalhoun1/Pilot/blob/main/landmarks/landmark_finder.py).

# Smoothing
The values returned by our object detection models can be a little erratic. When an object first appears in the view (after some movement), it can take a few frames for the bounding box to narrow down as far as it's going to. We want the best bounding boxes we can get, so I use a smoothing technique (if configured) where the object detection is repeated a given number of times until we have a nice set of samples. From that set of samples, we find means and standard deviations for the different bounding boxes. We drop any obvious outliers, and the mean of the remaining values becomes what we actually consider to be the landmark's bounding box. The process is a little more complicated, but that is the essence of it.

This wiki limits symbol representation a little bit (also I am not a mathematician). For purposes of describing the calculations, I will use the following notation:
* **↑** A ray from the front of the vehicle, or 0°, or on diagrams, I may not this as a ray named _Z_ (for zero).
* **∠↑ _LA_** Angle between 0° and where _LA_ visually appears. If you draw a ray from the vehicle center to _LA_, this represents the angle between **↑** and the _LA_ ray you just imagined.
* **※** Represents the current X,Y coordinates of the center of the vehicle.

# Calculating Direction
Once we have identified landmarks, which camera they each showed up on, and the pixel boundaries of each object, we can use that to find the angle of the center of each landmark, relative to the front of the vehicle. Then, we will end up with knowledge of things like _Landmark A is at 90°_ and _Landmark B is at -90°_. As long as our vehicle is not upside down, that tells us we are directly between the two landmarks. Of course, it's rarely going to be that simple. The diagram below shows the horizontal angles involved in the calculations we will need to do. To read through the code for this, a good place to start is the _extract_object_view_angles_ method of the [PositionEstimator](https://github.com/mattcalhoun1/Pilot/blob/main/position/position_estimator.py) class.

![Horizontal Angles](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/landmark_angle.png)

Starting with Landmark A, we want to find the position in degrees, where it appears visually, relative to the front of the vehicle (**↑**). 
1. Using boundary boxes given by the vision model(s), convert the pixel center of each landmark to _degrees from horizontal field of view center_, with 0° being the horizontal center. I'm going to spare the details of how I do that for now, but it's not that complicated.
2. Find the angle between **↑** and _C1_ (the camera horizontal focal center). This tells us at what degrees the camera is currently aimed.
3. Find the angle between _C1_ and _LA_. This tells us how far landmark A appears to be from the center of camera 1.
That is going to be the angle between **↑** and _C1_ (the camera horizontal focal center). 
4. Finding difference between the angles found in step 2 and 3 will provide us with visual horizontal position (in degrees) of the landmark, relative to the front of the vehicle (**↑**).

We repeat the steps above for every landmark and every camera. In addition to keeping the camera where the landmark was found, the pixel location, and the relative position (in degrees), we also store a _confidence_ value, which was provided by the vision model. If a landmark shows up twice (maybe the same camera saw it twice when rotation was smaller than the FOV), only the version with the highest confidence is used for future calculations.

# Calculating Distance
The best we can do, given only visually observable information with imprecise bounding boxes, is use a few trig calculations to _estimate_ distances. The following diagram shows the angles we have to work with. In this case, I have used a series of vertically-aligned IR lights as an example of a landmark. So, object detection _should_ have done a pretty decent job of identifying the boundaries for this. The code for this starts in the To read through the code for this, a good place to start is the _extract_distances_ method of the [PositionEstimator](https://github.com/mattcalhoun1/Pilot/blob/main/position/position_estimator.py) class.

![Vertical Angles Involved](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/visual_distance.png)

We also have to take altitude into account, as if the cameras are positioned higher or lower than the landmark, the landmark will appear shorter than if it were being observed with its center at camera level. To illustrate, lets assume the camera is at a _higher_ altitude than the landmark. In this case, we can project (imagine) a right triangle overlaying the view above, with the 90° angle vertically above the landmark. One of the legs is the projection "top", _PT_ (currently unknown). The hypotenuse, _LB_, is the segment between the camera and the landmark bottom. We use a second oblique triangle, with sides being _LB_ (landmark bottom), _LT_ (landmark top), and _LH_ (landmark height). 

![Vertical Angles Involved](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/visual_distance_projected.png)

In the diagram, _PT_ is the projection "top", and that is the value we are solving for. It represents the ground distance between the camera and the landmark. 

Beginning with the oblique triangle...
1. **Calculate ∠ _LH_ , or the visual height, _in degrees_, of the landmark**. I need to add a section on how that is done, but we basically use knowledge of the image resolution, the resolution of the down-scaled copy we fed to the object detection model, the current vertical field of view of the camera, and the boundary box height of the landmark.
2. **Find the degree/height ratio in our current view of the landmark**. By this, I mean how many degrees per inch, mm, or whatever unit the height is mapped in.
3. Use the degree/height ratio to **calculate how many degrees were added to the visual height of the landmark**, when we overlaid the projection. In the diagram, this is highlighted by the green dashed arc. It is the visual height (degrees) of the _projection extension_, if we were able to observe it.
4. **Find the visual projection height ∠ _PH_ (in degrees)** by adding the visual degree height of the landmark to the _projection extension_ degree height, and we now have a second angle in our right triangle (identified by the blue dashed arc).

Now back to the right triangle...
1. **Calculate the projection height _PH_** (camera altitude - landmark bottom) in units, not degrees. We know these values because altitude is available on the vehicle any time, and the unit height of the landmark is available by consulting the map.
6. Find the hypotenuse: _LB_ = _PH_ / sin(∠ _PH_ ) 
7. Finally find our ground distance, _PT_ = √( _LB_ ² - _PH_ ²)

# "Fuzzy" Trigonometry
After repeating the calculations above for every landmark found on every camera at one point in time, we have a lot of measurements, with varying degrees of accuracy. Any distances between two landmarks are known facts, based on our predefined map, which has concrete X,Y values for each landmark. Assuming the camera mounts have not been damaged, we can have high confidence in the vehicle-relative angle of each landmark (relative to the front of the vehicle), as reported by the object detection models. However, the vehicle-to-landmark distance measurements are _estimates_, based only on vision, which is a problem. 

Let's assume we have found two landmarks, which we will call _LA_ and _LB_. Let's also assume the object detection model did correctly identify these landmarks (which isn't an entirely safe assumption, but we'll ignore that for now).

| Measurement | Confidence Level | Description |
| ----------- | ---------------- | ----------- |
| \|\| _LA_ - _LB_ \|\| | Very High | As defined on the map, we can calculate the exact distance between _LA_ and _LB_ |
| ∠↑ _LA_ | High | As long as our camera view has not been altered in some way (vehicle bent/etc), we can be pretty confident on the measurement that tells us the degrees between the front of the vehicle and ↑ _LA_. |
| ∠↑ _LB_ | High | Again, we can be pretty confident in the degrees where _LB_ appears, relative to 0°. |
| \|\| **※** - _LA_ \|\| | Medium | Distance between vehicle center and _LA_. This measurement is based a few factors, mentioned in the distance section above. Since there is significant room for error in this measurement, we can only have Medium confidence. |
| \|\| **※** - _LB_ \|\| | Medium | Distance between vehicle center and _LB_. |

Focusing on just that pair of sighted landmarks, we can observe and calculate the visual degrees ∠ _LALB_ between the two (from the vehicle's perspective) using the known field of view, etc. In the diagram below, that angle is shown with the red arc. The other known, segment _LALB_, has a length of the distance between the two landmarks. 

# LIDAR
Another distance pass is done (if configured), that attempts to collect LIDAR-based measurements, for each landmark where that is possible. A system configuration determines whether this LIDAR pass happens. Additionally, each landmark defined in the map has a setting indicating whether the landmark _should_ be visible to LIDAR. If so, the second pass checks the LIDAR data at the horizontal angle believed to currently contain the landmark (within .5 degrees either direction). If we get a LIDAR hit that seems reasonable, we substitute that LIDAR measurement for the visual-based distance, and boost the confidence value of that distance measurement (which will leave shrink the search space on that particular value when the _Genetic Length Finder_ algorithm takes over. 

![Genetic Length Finder](https://github.com/mattcalhoun1/LVPS/blob/main/illustrations/coord_find_leg.png)

# Genetic Length Finder - Distance Estimate Improvement
Given that every vehicle-to-landmark measurement is either visually estimated or returned from LIDAR that has about a 2% margin of error, it is almost certain that if we try to triangulate with the measurements above, no triangle will match. Given that, we need to focus on the _estimated_ lengths, and play with them a little bit until we come up with some workable values. To accomplish this, I created a [genetic length finder](https://github.com/mattcalhoun1/Pilot/blob/main/trig/genetic_length_finder.py), which uses an evolutionary algorithm to find potential improvements to the estimated distances. I will probably add another section on that later, but the technique is summarized very well in _Grokking Artificial Intelligence Algorithms_ (Hurbans), as well as various other sources. Essentially it is repeatedly tries different potential values by 'mating' solution sets, finding the best performing ones and culling the low performers, until some condition is met (time limit, good enough solutions found, etc). I won't go much more into detail beyond that, except to say that search algorithm is coded in such a way that lower confidence values (visually-estimated distances) are allowed more room to 'explore' than higher confidence values (LIDAR). There is a lot to discuss there, but it needs a dedicated page with some code samples to adequately explain.

This search has to happen for each estimated distance. So, if there are a lot of visible landmarks, this can become a performance bottleneck. To improve performance, the code can do up to 3 of the searches simultaneously on different cores (both Nvidia Nano and Pi CM4 have only 4 cores, so I limit that to 3 for now). There is a lot of room for performance improvement in this particular area. While the genetic search algorithm does seem to work pretty well, it is very expensive, time-wise. A faster solution may be possible by making use of the __Fuzzy Circle__ techniques (Anand & Bharatraj). For now, I will leave that as a future optimization. 

# Extracting Coordinates and Heading
The length search algorithm will return many potential candidates for each vehicle-to-landmark distance. From each returned, we convert angles to slope, and use geometry to plot an X,Y coordinate. Then we try to determine if that position is even possible. The set of possibilities will include coordinates for where we are upside down and right-side up. We are only dealing with ground-dwelling vehicles at this point, so I throw out all coordinates where the two landmarks appear on the wrong sides. The map also has a fantastic hint. The map has boundaries of its own. Each coordinate pair is matched up against those boundaries, and if it is _too far_ out of bounds (according to a configured threshold), that coordinate pair also gets thrown out. After all of that, we are left with some possible coordinates that hopefully look quite similar.

# Clustering
In order to further narrow down and improve the coordinates before coming up with a final decision, we apply [K-Means Clustering](https://en.wikipedia.org/wiki/K-means_clustering), in two passes. The [Scikit Learn](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html) package is used to accomplish this. One pass calculates what the map-relative heading (remember, 0° means north in my coordinate system) for each potential potential position. We look at the mean/standard deviation among the headings, and if there is significant variance, we generate two clusters, based on heading, and choose the cluster that is densest (meaning it has the least heading variation among its headings). If we have done heading clustering, the less dense set of coordinates is thrown out. On the second pass, assuming we still have enough potential coordinates to look for density, we again check the mean and standard deviation to see if there is significant variance, this time we use distance from (0,0) as the metric. Again, if clustering is triggered, we divide into two groups using K-Means, and remove the set that has the least density. The code for this can be found [here](https://github.com/mattcalhoun1/Pilot/blob/main/position/position_estimator_with_clustering.py).

# Final Coordinate Selection
After clustering is applied, we are left with a significantly smaller set of potential coordinate values (sometimes none). Whatever is left, we find the centroid X,Y coordinate, and calculate what the heading would be, if the vehicle was sitting in that position. The centroid X, centroid Y, calculated heading, plus a calculated confidence value are returned as the final result. The confidence value is calculated based on things like how many LIDAR hits we received, how many landmarks were found, and other criteria.

# References
Hurbans R. (2020). Evolutionary Algorithms.  In R. Hurbans, Grokking Artificial Intelligence Algorithms (pp. 91-135). _Manning_.

Anand C.J. & Bharatraj, J. (2018). Gaussian Qualitative Trigonometric Functions in a Fuzzy Circle. __Hindawi__, 10.1155/2018/8623465. https://doi.org/10.1155/2018/8623465

K-means Clustering. (n.d.). In Wikipedia. Retrieved November 4, 2023, from https://en.wikipedia.org/wiki/K-means_clustering