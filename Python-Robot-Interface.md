We can interact with the DVRK using a python interface. This interface can be found in the BerkeleyAutomation/dvrk_utils github repository. All the methods can be found in the robot.py file. Simply copy and paste this file into your working directory and import it as a python module into your script.

Example usage of the python interface can be found in the `dvrk_utils\src\simple_cartesian_interpolate.py` file.

The following is a summary of the most important methods that you will be using 99% of the time.

## Initializing Arm Objects
Each arm is commanded individually and an arm object can be initialized as follows:
```python
import robot                     # import the python interface
psm1 = robot.robot("PSM1")       # create an object for PSM1
psm2 = robot.robot("PSM2")       # create an object for PSM2
```

## Open and Closing Grippers
The robot grippers can be opened and closed by providing a gripper angle in degrees. The max gripper angle varies depending on which tool is used but the value is usually around 80 degrees. Commanding a larger gripper angle will simply open the grippers to their maximum angle. Negative gripper angles can be provided to increase each tool's grasp pressure.

```python
psm1.open_gripper(80)            # open the PSM1 gripper to 80 degrees
psm2.open_gripper(-20)           # tightly close the gripper on PSM2
psm2.close_gripper()             # alternate way of closing the grippers
```

## Recording Tool Tip Pose
An arm's tool tip pose can be recorded using the following command:
```python
psm1.get_current_cartesian_position()  # get position of PSM1
psm2.get_current_cartesian_position()  # get position of PSM2
```
This method returns a tfx pose in the repective arm's local robot frame.

## Commanding Tool Tip Pose
We can command the robot in two ways. First, we can simply provide the arm with a goal pose as shown below. The interpolate flag is used to specify where the robot should smoothly move to its goal position or move there directly. Only turn the interpolate flag off for motions over short distances (less than 5mm)
```python
pose = tfx.random_pose() # this is just an example, DO NOT command the robot to a random pose
psm1.move_cartesian_frame(pose, interpolate=True)  # PSM1 will smoothly move to its goal position
```
We can also move the arm using linear interpolation. This is useful when we want to control the arm speed. An example of this is shown below. The first parameter is the goal pose and the second parameter is the speed (in meters/sec). For the safety of the robot, do not specify a speed greater than 0.06
```python
pose = tfx.random_pose() # this is just an example, DO NOT command the robot to a random pose
psm1.move_cartesian_frame_linear_interpolation(pose, 0.01)  # PSM1 will linearly interpolate to the goal pose at 0.01 meters/sec
```
