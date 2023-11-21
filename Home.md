![Header](https://github.com/mattcalhoun1/LVPS/blob/main/images/NewHeader_900_500.png)

# What is LVPS
LVPS is a non-GPS positioning system that is capable of using only vision to transform any area into grid, based on the cartesian coordinate system. Almost any objects that can be recognized by an object detection model can be configured as a _landmark_ on a json _map_, and if 2 or more of these _landmarks_ are visible to camera(s), LVPS is able to transform what it's seeing into an X,Y position and heading, which enables an autonomous robot to plan a route and navigate an area much more easily. The accuracy can be improved if LIDAR is also on board, but that is not required. Much of the code for this system is available in my public repos, but the _Pilot_ app, which does all the calculations and more, I have not yet shared. You can read more about the various components and technologies by starting [here](https://github.com/mattcalhoun1/LVPS/wiki/LVPS).

# Project Status
This system is currently being tested, but you can read about how it works by looking through this wiki.

# About Me
I am building this system for fun, and as a capstone project for my master's degree in A.I. You can find more about my background on [LinkedIn](https://www.linkedin.com/in/matt-calhoun-74572828/).