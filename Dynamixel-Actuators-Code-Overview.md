## Overview
This section of the Wiki will cover the low-level code for some of the Dynamixel custom device drivers. The code for the Dynamixel blocks is located under `/Custom_Library/Dynamixel_Actuators/`. Inside this directory, you will find a `src` folder and an `include` folder, as well as a device driver file called `Dynamixel_Controller.m`. This device driver acts as the universal controller for the manipulator. You will only ever have ONE of these in your diagram; you can change the control mode by sending a 0, 1, 2, or 3 to the device driver (more on that below). Depending on which control mode you are in, the expected input for each joint changes. 

NOTE: In order to switch modes, you must go from your current mode to DISABLED (mode 0); after you have disabled the actuators, you can set the new mode (for example, if you want to do torque control in phase #1, and then switch to the position controllers in phase #2).

## Device Driver Details
The first section from the device driver to understand is the properties section:

    properties
        
        POSITION_P_GAIN   = 400;
        POSITION_I_GAIN   = 0;
        POSITION_D_GAIN   = 200;
        MAX_POSITION      = 3072;
        MIN_POSITION      = 1024;
        MOVE_TIME         = 0;
        CURRENT_LIMIT     = 850;
        SPEED_P_GAIN      = 100;
        SPEED_I_GAIN      = 1920;
        VELOCITY_LIMIT    = 1023;
        ACCELERATION_TIME = 0;

    end

This section lists the properties of the Simulink block that you will be bale to edit, as well as their default values. The definitions for the properties are as follows:

`POSITION_P_GAIN`: This sets the proportional gain for the POSITION CONTROL MODE.

`POSITION_I_GAIN`: This sets the integral gain for the POSITION CONTROL MODE.

`POSITION_D_GAIN`: This sets the derivative gain for the POSITION CONTROL MODE.

`MAX_POSITION`: This sets the maximum allowable position for the actuators. The range is 0 to 4096; this corresponds to -PI to PI. So the default limit is -PI/2 to PI/2, which is the hardware limit for the manipulator joints.

`MIN_POSITION`: This sets the minimum allowable position for the actuators. 

`MOVE_TIME`: This controls the period of time over which the joints will move to their commanded positions.

`CURRENT_LIMIT`: This defines the maximum current (and therefore the maximum torque) of the actuators when in TORQUE CONTROL MODE. The range is 0 to 1023, where at 1023 the actuators will use 100% of their maximum torque. At 512, they will use 50% of their maximum torque. The stall torque for these actuators is 6 Nm.

`SPEED_P_GAIN`: This defines the proportional gain for the SPEED CONTROL MODE.

`SPEED_I_GAIN`: This defines the integral gain for the SPEED CONTROL MODE.

`VELOCITY LIMIT`: This sets the maximum angular velocity of the joints when in SPEED CONTROL MODE. The range is 0 to 1023 and the units for each increment are 0.229 RPM (so the maximum speed setting is 234 RPM). By default, we leave this essentially unlimited (1023).

`ACCELERATION_TIME`: This parameter defines the time to achieve the desired velocity in SPEED CONTROL MODE.




