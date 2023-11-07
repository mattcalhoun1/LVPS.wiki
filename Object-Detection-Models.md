# Tensorflow
My models are [Tensorflow](https://www.tensorflow.org/) models, as it is quite standard and very well-supported across many devices. There is a lot of good documentation, and an excellent selection of pre-trained models to facilitate transfer learning with good results.

The object detection models will be running on somewhat computationally limited devices (although the Nano and CM4 are quite impressive for their size), so I am sticking with the [Lite version of Tensorflow](https://www.tensorflow.org/lite). I did experiment with non-lite models on the Nano, which it has a GPU optimized for. However, for my images (I want at 640x640 to run through the models to enable my 'patterns' to work well), the fully-fledged Tensorflow models were too much for the Nano and basically froze it.

# SSD Mobilenet V2
| Transfer Learning | Label Studio | 
| ----------------- | ------------ |
| To train my models, I started with [SDD Mobilenet V2](https://www.kaggle.com/models/iree/ssd-mobilenet-v2) as a base model. This model is pre-trained on the COCO data set, which is a big batch of some random household images. As part of the training, it learns various things, that make it so that with just a little further customization/training, it can learn to find whatever household objects you like. I then further trained the model on the 2,000 or so images I captured and labeled my self (ugg), using [Label Studio](https://labelstud.io/), which is a great tool by the way. The labeling took days, and at some points my clicking finger became unresponsive, but somehow I persevered, and we now have a couple of trained models that seem to work pretty well. | ![Windmill](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/studio.png) |

# Basement Model
This model is trained to find objects that happen to be sitting in my basement (which I acquired from Hobby Lobby). I selected random objects that seemed they would be easy to distinguish and somewhat symmetrical. 
| Object | Image | Description |
| ------ | ----- | ----------- |
| Windmill | ![Windmill](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/windmill.png) | The model seems to _love_ this thing. I mean, if just a fraction of it is visible, the model finds it every time. I think the pattern of the blades makes it obvious. This was a great choice. |
| Cat Tree | ![Tree](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/cat_tree.png) | The model almost always finds this as well, and its symmetry make it easily identifiable from all sides. |
| House | ![House](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/house.png) | This is a small cabin, and the model does a good job of finding it. However, it does get a little weird with the boundary boxes sometimes with this one. |
| Cone | ![Tree](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/cone.png) | I thought this would be great, but so far I'm less than impressed with results. We'll see. |
| Pineapple | ![Pineapple](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/pineapple.png) | This one needs some more experimentation, but the model does seem to find it pretty well. |
| Gazing Ball | ![Gazing Ball](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/gazing_ball.png) | The model finds this everywhere, even when it's _not_ there. I have not figured what it appears similar to, but this may not be a great choice. |
| Speaker | ![Speaker](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/speaker.png) | This one doesn't seem to be very recognizable, but time will tell. |
| Doll House | ![Doll House](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/dollhouse.png) | This is my wildcard. I haven't actually tried it on the map yet. I don't even know where it came from (not Hobby Lobby). |

# Lights Model
The second object detection model I am working with is trained to locate a certain model of IR lights (although it does find other lights as well). I chose a camera-mounted rechargeable IR light that is easy to acquire from Amazon. 

| Object | Image | Description |
| ------ | ----- | ----------- |
| Single IR Light | ![Horizontal Angles](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/lights.png) | This is the IR light the object detection model is trained to find. That is the _only_ thing this model knows how to find. |

In the case of _IR Light_ objects, a secondary algorithm runs against the findings from the light model. All located lights and their locations are searched for patterns that match up with any of the following, which can be marked as landmarks on the map.
| Pattern | Description | Example |
| ------- | ----------- | ------- |
| Vertical Line | Grouping of 3 or more lights in a vertical pattern. Different landmarks can have different numbers of lights. | ![Lights Vertical](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/light_landmark.png) |
| Square | Grouping of 4 lights in a square pattern. | ![Lights Square](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/lights_square.png) |
| Triangle | Grouping of 3 lights in a triangle pattern (oriented sideways). | ![Lights Triangle](https://github.com/mattcalhoun1/LVPS/blob/main/images/models/lights_triangle.png) |

Looking for _patterns_ of lights, rather than individual objects (like on the basement model) is very effective at countering one of the shortcomings I've been finding with my detection models. The boundary boxes identified by the Tensorflow models are almost always a little to large or small, meaning the object will be reported as taller, shorter, wider, or more narrow than it actually appears in the image. As long as the _center_ of the object is good, the angle relative to the camera base is going to be a good reading. However, given that size is directly based on the bounding box height, that measurement is almost certainly incorrect. By combining objects into a pattern, the size of each one doesn't matter, so much as the center of each object. If the light pattern is a series of vertical lights, and the height of the landmark is considered to be the distance between the center of the top light and bottom light, the height (in pixels) becomes quite accurate, even with the bounding boxes being too large or small. For that reason, light-based landmarks receive a higher priority within this set of calculations.

# Interpreting Images
A detailed description of how the bounding boxes are converted to position can be found on the [LVPS Algorithm](https://github.com/mattcalhoun1/LVPS/wiki/Positioning-Algorithm) page. However, a quick summary of the process is shown in the images here.
| Interpreting Images and Object Detection Model Output |
| ------------ |
![Image Example](https://github.com/mattcalhoun1/LVPS/blob/main/images/vision/cropped_model_overlay.png) |
| ![Finding Landmarks](https://github.com/mattcalhoun1/LVPS/blob/main/images/vision/cropped_model_overlay_grid.png) |
| ![Distances](https://github.com/mattcalhoun1/LVPS/blob/main/images/vision/triangle.png) |
| ![Landmark Angles](https://github.com/mattcalhoun1/LVPS/blob/main/images/vision/angles_overlay.png) |