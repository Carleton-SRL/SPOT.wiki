The robotic manipulator has it's own special custom blocks, which will be summarized here. This guide is intended for high-level users. To make low-level changes to the code, please refer to the relevant section of the Wiki. These blocks were developed using MATLABs guide for [device drivers](https://www.mathworks.com/help/supportpkg/armcortexa/ug/overview-of-the-device-driver-system-object-structure.html). The [C++ API](https://github.com/ROBOTIS-GIT/DynamixelSDK) for the actuators (Dynamixel) is available online on [their wiki](https://emanual.robotis.com/docs/en/dxl/mx/mx-64-2/). When the arm needs to be used in an experiment, follow this procedure:

1. Open the experiment diagram. From there, open the Simulink Library and navigate to the SPOT Custom Library section.

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/SpotCustomLib.png)

2. Open the Dynamixel Functions sub-library to find all the currently available functions for the robotic manipulator.

3. There are three basic functions for the arm that will meet the needs of most researchers: position control, speed control, and torque control. Position and speed control are self-explanatory, however torque control is a bit unintuitive. "Torque" in this case is the current sent to the actuator. There is a calibration function inside the torque control block that converts the current command to a torque (they are proportional), but there is no direct torque sensor on the actuator.

3. Once you have decided how you want to control the actuators, you need to insert the "Initialize for XXX" block into the top layer of the diagram. You only need to do this once, and you CANNOT have more then one of these initialization blocks present.

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/InitializeForPosition.png)

4. Double click on the block to access the settings. In the case of the position controller, you will find the PID gains for the actuator, the limits for the position (in bits), and the move time (which indicates how many ms the arm should spend moving to the desired position).

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/InitializeForPosition_Options.png)

5. To actually move the arm, go to the location where you want the movement to occur, and drag in the MoveArm_Position block (if you are doing position control). Then, you simply need to feed in the desired join angles in radians, and the arm will follow the position commands.

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/MoveArmPosition.png)

Note that the arm will be locked in the final commanded position until the experiment is completed. Also note that you can have more then one MoveArm_Position block, so you can command more then one trajectory.




