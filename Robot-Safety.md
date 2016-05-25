The following a list of best practices to ensure the safety of the user and the robot.

* Do NOT apply exessive pressure to PSMs or MTMs after power is engaged. Intead hold down the white buttons on the top of the arms to freely move the arms.
* Do NOT push the tool tip into the cannula of the arm. The tool may try to rotate while in the cannula, resulting in potential damage to both the arm and tool.
* Always have the E-STOP button on hand nearby. The button should needs to be pressed with a fair amount of force in order to engage. Pressing the E-STOP button will disengage power to the robot. The E-STOP button can be release by twisting the button. Do NOT release the E-STOP until the teleop GUI has been closed.
* Do NOT home the robot if the tool tips are in contact with the workspace
* Do NOT home the robot if the tools are not attached to both arms
* Do NOT place your fingers in the workspace of the robot when the right pedal is pressed to enable teleoperation. Due to flaws in gravity compensation, the arms can jump quickly to a nearby position. Instead wait until teleop is engaged before interating with the tool tips.
* Do NOT engage the right pedal if the tool tip poses do not match the pose of the masters. When the masters are engaged the PSMs will immediately try to match the pose of the masters by rapidly rotating. This can damage the tool tips if they are interacting with the workspace.
* Do NOT unplug or turn off any of the controllers while the robot is powered on.
* Do NOT build or update the cisst/saw binaries while the robot is powered on.
* Do NOT leave the robot powered on without supervision (e.g. overnight)
