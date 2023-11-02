# Lightweight Vision Positioning System

I am building a positioning system, which uses vision to navigate. It seems the DIY community is sort of empty-handed, when it comes to options for a good indoor positioning system, which would facilitate easier development of robots that do tasks which require navigation or searching. Based on the 5 minutes of research I did, most indoor positioning systems that attempt to be highly accurate rely on beacons of some sort (BLE, wifi), rather than just vision. These systems seem to be high end, and in most cases, require a lot of onsite setup. In all honesty, I did not spend more than 5 minutes researching this, because I don't want to find any solutions (because I want to build one).

I have high hopes for implementing various applications on this positioning platform (mow my yard, find coins in the sofa, etc). But initially, for purposes of this degree capstone iteration of the project, I will focus on creating _just_ the positioning system (LVPS). The system will be initially composed of:

** Vision Models **
* The following vision models that are deployable to mobile devices:
* * An infrared light object detection model
* * A second detection model that can locate random objects that I will set around the area

** Portable Map Format **
A simple json mapping format, which lets overlay a cartesian coordinate system on any area, blocking out certain areas, setting boundaries, and defining where 'landmark' objects can be found, to assist in positioning.

** Positioning Software **
A code library that is able to retrieve live images from multiple cameras and use that, in combination with a map, to determine current location and heading, from the point of view of the cameras. For a host system that is using the positioning system, a simple method call to "get_coords_and_heading()" should return an x,y coordinate, heading (degrees), and confidence indicator.

** Rest Service **
A simple rest service that hosts the maps and models in a way that makes them easily available to robots within the system. The service should also provide centralized place for robots to log their locations, so they can be tracked and easily retrieved later. This service can be hosted by one of the robots, if desired. Ideally, the robots should be able to navigate just fine without this, they would just need to connect to it initially to download maps/models/etc.

** Mobile App **
A mobile app that give me visibility into the maps, locations, and movements of robots or devices that are using the system.

** Reference Robot(s) **
A reference "robot" of some sort that implements the bare minimum capabilities required to 'host' the positioning system. The robot may or may not be able to move independently and perform higher-level functions, such as 'search', but I will make that determination a few weeks into the project. Additional, more-functional robots may be added, time permitting.

It may seem some of the components and such are unnecessarily complicated or process-intensive for use on a small robot. However, the prototypes I am initially building for this system are really only intended to flush out any issues with the positioning, not so much to accomplish a physical task. Those would be applications that can make use of this platform, and the sizing/design considerations would need to be specific for any application. My prototypes have multiple cameras that can be rotated, but that could certainly be downsized. Most of what you will see in my prototypes can certainly be improved or downsized, I am choosing to focus my effort on the software side of things.


 