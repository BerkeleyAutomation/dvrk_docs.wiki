# DVRK Drivers and Basic Software Installation
The following libraries developed at John Hopkins University are necessary for interfacing with the DVRK:

1. **cisst/saw:** Contains a series drivers and applications for the da Vinci Research Kit.
2. **cisst-ros:** A library that provides an bridge between cisst and ROS.
3. **dvrk-ros:** Contains ROS packages for the DVRK (robot meshes, ros messages, python api)

## Installation Instructions

1. Follow the instructions in following link to install ciss-saw:
    [cisst-saw Installation](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Build)
    As of March 2016, the automatic build does not work. Please use the manual build to perform the installation.
    Add the following line to the .bashrc following installation:
    `source ~/dev/cisst/build/cisst/cisstvars.sh`
2. Next follow the instructions here to install cisst-ros: [cisst-ros Installation](https://github.com/jhu-cisst/cisst-ros)
    Please note that the repository should be cloned into the catkin workspace even though it is cloned as a git submodule in the cisst-saw installation. Also note that catkin build and not catkin_make should be used in the installation process.
3. Follow the instructions here to install dvrk-ros: [dvrk-ros](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/CatkinBuild)
    Note that catkin build and not catkin_make should be used in the installation process.

### Hardware Calibration

1. The DVRK needs to be calibrated before use. Following the instructions in the link below to generate the configuration files for each MTM(Master Manipulator) and PSM(Patient Side Manipulator).
[XML Configuration](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/XMLConfig)
2. The firewire connections can be tested using qladisp. Refer to the following document for additional information:
[Hardware Testing](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Hardware)
3. This calibration step updates the xml files generated in Step 1 using the `.cal` files provided by Intuitive. The controller should be directedly connected over firewire to the computer and only one controller box should be in the ESTOP chain. Follow the instructions in the following to calibrate the hardware and update the XML files:
[Hardware Calibration](https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Calibration)