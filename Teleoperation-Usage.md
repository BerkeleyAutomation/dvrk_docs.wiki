The teleoperation GUI can be started by running the following command from the home folder of the davinci computer:
`./teleop`

This simply executes a shell script that executes the following command:
`rosrun dvrk_robot dvrk_console_json -j ~/dev/cisst/cisst-saw/sawIntuitiveResearchKit/share/calibration_files/console-MTMR-PSM1-MTML-PSM2-Teleop.json`

This launches a ros node that constructs a teleoperation GUI based on a json configuration file.

## Robot Initialization Safety Checklist
Before the robot is turned on, please perform each step in the following checklist:

1. Ensure that both arms have a tool installed
2. Ensure that both tool tips have been inserted past the canulla.
3. Ensure that both tool tips are not interacting with the workspace and are able to rotate freely (ex: palpation probe should not be attached


## GUI Instructions

1. Select the 'Home' state from the main tab of the GUI to begin the homing process for both the PSMs and MTMs. During this process both components of the system will rotate to find their roll joint limits.
2. Now select the 'Teleop' state. This will cause the MTMs to match the pose of the PSMs. The robot is now ready for teleoperational use.
3. The MTMs can be engaged by pressing the right most pedal. Note that unlike a clinical da Vinci setup, the masters don't have gravity compensation when engaged. As a result, one should not let go of the masters while the right pedel is pressed as this will cause both masters to fall.
4. The MTMs can be repositioned in the workspace by pressing the clutch, or leftmost pedal. Note that the MTMs can only be repositioned in position and not orientation. Care should be taken to not force the MTMs into a different orientation while clutching.

## Other options
* Individual master/slave pairs can be enabled by selecting the MTMR-PSM1 or MTML-PSM2 tabs and selecting the enable option.
* PID gains can be updates to improve system tracking
