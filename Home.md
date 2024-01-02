![Header](https://github.com/mattcalhoun1/LVPS/blob/main/images/NewHeader_900_500.png)

# What is LVPS
LVPS is a non-GPS positioning system that is capable of using only vision to transform any area into grid, based on the cartesian coordinate system. Almost any objects that can be recognized by an object detection model can be configured as a _landmark_ on a json _map_, and if 2 or more of these _landmarks_ are visible to camera(s), LVPS is able to transform what it's seeing into an X,Y position and heading, which enables an autonomous robot to plan a route and navigate an area much more easily. The accuracy can be improved if LIDAR is also on board, but that is not required. Most (or all) of the code for this system is available in my public repos. You can read more about the various components and technologies by starting [here](https://github.com/mattcalhoun1/LVPS/wiki/LVPS).

# Short Demonstration
[![Short Search Demonstration](https://img.youtube.com/vi/4Bum-ED4Oyw/0.jpg)](https://www.youtube.com/watch?v=4Bum-ED4Oyw)

# Documents
[Capstone Document](https://github.com/mattcalhoun1/LVPS/blob/main/docs/Capstone.docx) - Detailed documentation of how LVPS works. This contains much of the same information that can be found in this wiki, but in more formal detail.

[Cooperative Autonomous Search Robots](https://github.com/mattcalhoun1/LVPS/blob/main/docs/CooperativeAutonomousSearchRobots.docx) - Idea (partially implemented) for utilizing LVPS, or any other positioning system, along with reinforcement learning to train robots on cooperative tasks.


# Project Status
This system is currently being tested, but you can read about how it works by looking through this wiki.

# About Me
I am building this system for fun, and as a capstone project for my master's degree in A.I. You can find more about my background on [LinkedIn](https://www.linkedin.com/in/matt-calhoun-74572828/).