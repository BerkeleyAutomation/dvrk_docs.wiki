## tfx
tfx is a utility library that allows us to manipulate pose objects more easily in python. It let's us easily construct objects and apply transforms to them. It's also a ROS package and interfaces with ROS tf. Our python robot interface uses tfx pose objects to command and receive robot pose. More information on tfx can be found here: [tfx](https://github.com/BerkeleyAutomation/tfx).

## E-STOP Daisy Chaining
The E-STOP system is set up so that all the controllers are daisy chained together. As a result if one controller loses power, all the controllers will lose power. Conversely all the controllers need to be turned on in order to use the system. However in some cases it may be useful to set up the E-STOP system with only one controller. More information about the E-STOP wiring can be found here: [E-STOP Wiring](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/ESTOP)

## Useful ROS Packages
* tfx (see above)
* image_view: lightweight utility to visualize ROS image topic
* rviz: a visualizer for a variety of ROS messages including poses, points, images, point clouds, and robot models
* tf: lets a user track multiple coordinates frames over time
* smach: a library for a more formal development of finite state machines
