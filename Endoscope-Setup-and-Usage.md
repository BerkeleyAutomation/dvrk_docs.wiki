The DVRK endoscopic stereo vision system contains the following components:
* stereo camera sensor
* endoscope
* 2 camera control units
* optical light source
* focus control unit

## Setting Up the Vision System

1. First the stereo camera sensor should be mounted to the endoscope. Ensure that the glass lens surfaces are clean and smudge free before installation. Carefully screw the endoscope onto the sensor unit. Note that the screw threads are plastic  and tacky and can easily get stuck.
2. Screw the two fiber optic cables into the two ports at the base of the endoscope. These are used to provide lighting for the workspace. The red circles in the image below highlight the screw points for the optical cable.
![Endoscope Image](images/endoscope_fiber_optics.JPG)
3. The other end of the optical cables should be attached to the optical light source.
4. Next attach the cable for the focus controller and left and right cameras as shown below. The focus port is circled in red and the left and right camera cables are circled in blue.
![Camera Cables Image](images/camera_cables.jpeg)
5. Attach the other end of the camera cables into the camera control units. The focus cable should be attached to the focus control unit. The focus port is circled in red and the camera cables are circled in blue.
![Camera Cables Image 2](images/camera_cables2.jpeg)
6. Next attach the cables at the back for the camera control units. A serial cable is connects the two units to each other. This cable is highlighted in red. Two cables are used to attach each control unit to a power brick. These cables are highlighted in green. Finally each control unit is attached to the computer via SDI cables. These cables are highlighted in blue.
![Camera Control Unit Cables Image](images/camera_control_unit_cables.jpeg)
7. Attach the SDI cables leading out of the camera control units into the BlackMagic Deck Link Duo card installed on the appropriate computer.
8. Finally attach the power inputs for the focus controller as well as the optical light source.

## Endoscope Drivers
1. Once connected the endoscopes can be tested using the Media Express utility from BlackMagic.
2. The endoscope ROS node can be started using the following command:
`roslaunch gscam endoscope.launch`
The media express utility should not be running at the same time as the ROS node.
