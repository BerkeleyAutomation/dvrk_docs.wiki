## What is ROS?
At its a core, Robot Operating System(ROS) is a message passing platform that allows interacting between processes connected over a network. It also contains useful tools and packages for building a robotic platform. The following are our common uses for ROS.

1. Commanding goal pose commands to the robot
2. Receiving live images from the endoscope
3. Querying or publishing environmental information such a tracked needle pose or robot joint angles

## ROS Installation
Instructions for installing ROS can be found at the following link:

[ROS Installation Instructions](hhttp://wiki.ros.org/jade/Installation/Ubuntu)

## Important Installation Notes:

1. Our instructions link to the Jade version installation. However note that it is easy to install multiple versions of ROS on the same computer.
2. Select the full installation option


# ROS Tutorials
A full list of ROS tutorials can be found at the following link:  [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials).

However it's time consuming and unnessary to complete all the tutorials before using the system. The following is a list of the most important tutorials to follow:

1. [Installing and Configuring Your ROS Environment](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)
2. [Navigating the ROS Filesystem](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem)
3. [Creating a ROS Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)
4. [Building a ROS Package](http://wiki.ros.org/ROS/Tutorials/BuildingPackages)
5. [Understanding ROS Nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)
6. [Understanding ROS Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)
7. [Using rqt_console and roslaunch](http://wiki.ros.org/ROS/Tutorials/UsingRqtconsoleRoslaunch)
8. [Creating a ROS msg and srv](http://wiki.ros.org/ROS/Tutorials/CreatingMsgAndSrv)
9. [Writing a Simple Publisher and Subscriber](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)
10. [Examining the Simple Publisher and Subscriber](http://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)

Note that after covering the above tutorials, it is important to understand every line of in Tutorial 9 as this provides the basic framework nearly all the ROS scripts that we write.


A list of useful ROS libraries can be found here: [Useful ROS Libraries](./useful_ROS_libraries.md)