# Overview
This section of the Wiki will cover the low-level code for some of the Dynamixel custom device drivers. The code for the Dynamixel blocks is located under /SPOT/Custom_Library/Dynamixel_Actuators/. There are many functions in this library; we will only cover the position control functionality. However, the other code is generally similar, but reads and writes to different addresses.

# Device Driver
There are many device drivers in this library, but we will focus on the position control. There are two main drivers that accomplish this: the InitializeForPosition driver and the MoveArm_Position driver. The InitializeForPosition sets up the parameters for the actuators; this includes the PID gains, the minimum and maximum position, and the move time. The main code block is as follows:

    methods (Access=protected)
        function setupImpl(obj)
            if isempty(coder.target)
                % Place simulation setup code here
            else
                % Call C-function implementing device initialization
                 coder.cinclude('dynamixel_sdk.h');
                 coder.cinclude('dynamixel_functions.h');
                 coder.ceval('initialize_dynamixel_position_control',obj.P_GAIN, obj.I_GAIN, ...
                     obj.D_GAIN, obj.MAX_POSITION, obj.MIN_POSITION, obj.MOVE_TIME);
            end
        end
        
        function stepImpl(~,~)  
            if isempty(coder.target)
                % Place simulation output code here 
            else
                % Call C-function implementing device output
            end
        end
        
        function releaseImpl(obj) %#ok<MANU>
            if isempty(coder.target)
                % Place simulation termination code here
            else
                % Call C-function implementing device termination
                % Call C-function implementing device initialization
                 coder.cinclude('dynamixel_sdk.h');
                 coder.cinclude('dynamixel_functions.h');
                 coder.ceval('terminate_dynamixel');
            end
        end
    end

Note that this code does not include any functions in the stepImpl() method. This is because the code in this driver must be executed only once. Once might think that the position control code could be added to this method, but this would not work in this case. It is highly likely that a user might want to control the arm in two different subsystems (for example, move the arm to an initial location in Phase #1, then move it again in the experiment phase). Because of the nature of device driver blocks, this would result in the arm initialization happening twice in one diagram. This results in a plethora of errors. Thus, the initialization block must be used only once at the top of the diagram, and the move arm functionality must be split off into a standalone driver. The relevant code block from the MoveArm_Position driver is as follows:

    methods (Access=protected)
        function setupImpl(~)
            if isempty(coder.target)
                % Place simulation setup code here
            else
                % Call C-function implementing device initialization
            end
        end
        
        function stepImpl(~,u1,u2,u3)  
            if isempty(coder.target)
                % Place simulation output code here 
            else
                % Call C-function implementing device output
                %coder.ceval('sink_output',u);
                 coder.cinclude('dynamixel_sdk.h');
                 coder.cinclude('dynamixel_functions.h');
                 coder.ceval('command_dynamixel_position', u1, u2, u3);
            end
        end
        
        function releaseImpl(obj) %#ok<MANU>
            if isempty(coder.target)
                % Place simulation termination code here
            else
                % Call C-function implementing device termination
                %coder.ceval('sink_terminate');
            end
        end
    end

This driver block has three scalar inputs: u1, u2, and u3. These correspond to the shoulder, elbow, and wrist actuator respectively. These inputs are the desired joint angles in radians. **Zero** radians results in the arm being fully extended, -pi is 180 degrees counterclockwise about the z-axis of the body-fixed frame of the platform, +pi is 180 degrees clockwise about the z-axis of the body-fixed frame of the platform.

# Source Code
The source code for the Dynamixel actuators is located in dynamixel_functions.cpp, located in the _src_ folder. All functions for all currently available capabilities are located in this file. These functions allow for the following control and data collection:

* **initialize_dynamixel_position_control()** - Initialize for position control (desired angle as an input).
* **initialize_dynamixel_speed_control()** - Initialize for speed control (desired angular velocity as an input).
* **initialize_dynamixel_PWM_control()** - Initialize for pulse-width-modulation control (using a PWM signal as an input).
* **initialize_dynamixel_special_control()** - Initialize for mixed control (desired current as an input to shoulder and elbow, desired position as an input to the wrist).
* **initialize_dynamixel_current_control()** - Initialize for current control (desired torque - which is proportional to current - as an input).
* **initialize_dynamixel_arm_gripper_control()** - Initialize tendon driven gripper for position control (desired angle as an input).

In the same source file, there are additional functions which command the previous initialization functions. The following code is used to command the angle of the actuator:

	void command_dynamixel_position(double JOINT1_POS_RAD, double JOINT2_POS_RAD, double JOINT3_POS_RAD )
	{
		
		// Define the transmission failure code
		int dxl_comm_result   = COMM_TX_FAIL;
		bool dxl_addparam_result = false;
		uint8_t param_goal_position_1[4];
		uint8_t param_goal_position_2[4];
		uint8_t param_goal_position_3[4];
		
		// Convert the commanded position from radians to raw bits
		double JOINT1_POS_BITS  = nearbyint(651.74*JOINT1_POS_RAD + 2048);
		double JOINT2_POS_BITS  = nearbyint(651.74*JOINT2_POS_RAD + 2048);
		double JOINT3_POS_BITS  = nearbyint(651.74*JOINT3_POS_RAD + 2048);
		
		// Allocate goal position value into byte array
		param_goal_position_1[0] = DXL_LOBYTE(DXL_LOWORD(JOINT1_POS_BITS));
		param_goal_position_1[1] = DXL_HIBYTE(DXL_LOWORD(JOINT1_POS_BITS));
		param_goal_position_1[2] = DXL_LOBYTE(DXL_HIWORD(JOINT1_POS_BITS));
		param_goal_position_1[3] = DXL_HIBYTE(DXL_HIWORD(JOINT1_POS_BITS));
		
		param_goal_position_2[0] = DXL_LOBYTE(DXL_LOWORD(JOINT2_POS_BITS));
		param_goal_position_2[1] = DXL_HIBYTE(DXL_LOWORD(JOINT2_POS_BITS));
		param_goal_position_2[2] = DXL_LOBYTE(DXL_HIWORD(JOINT2_POS_BITS));
		param_goal_position_2[3] = DXL_HIBYTE(DXL_HIWORD(JOINT2_POS_BITS));
		
		param_goal_position_3[0] = DXL_LOBYTE(DXL_LOWORD(JOINT3_POS_BITS));
		param_goal_position_3[1] = DXL_HIBYTE(DXL_LOWORD(JOINT3_POS_BITS));
		param_goal_position_3[2] = DXL_LOBYTE(DXL_HIWORD(JOINT3_POS_BITS));
		param_goal_position_3[3] = DXL_HIBYTE(DXL_HIWORD(JOINT3_POS_BITS));
		
		// Initialize the dxl_error variable
		uint8_t dxl_error = 0;
		
		// Send the raw (0->4096) initial position value.
		dxl_addparam_result = groupBulkWrite.addParam(1, ADDR_MX_GOAL_POSITION, 4, param_goal_position_1);
		dxl_addparam_result = groupBulkWrite.addParam(2, ADDR_MX_GOAL_POSITION, 4, param_goal_position_2);
		dxl_addparam_result = groupBulkWrite.addParam(3, ADDR_MX_GOAL_POSITION, 4, param_goal_position_3);
		
		dxl_comm_result = groupBulkWrite.txPacket();
		groupBulkWrite.clearParam();
		
	}

Note that while the function input on the user side is the joint angle in radians, the actual input to the API call is in bits from 0 to 4096. The encoder output can also be read using the following function:

	void read_dynamixel_position(double* JOINT1_POS_RAD, double* JOINT2_POS_RAD, double* JOINT3_POS_RAD, double* JOINT1_SPEED_RAD, double* JOINT2_SPEED_RAD, double* JOINT3_SPEED_RAD)
	{
		
		// Define the transmission failure code
		int dxl_comm_result   = COMM_TX_FAIL;
		bool dxl_addparam_result = false;

		// Syncread present position and velocity
		dxl_comm_result = groupSyncRead.txRxPacket();
		
		int32_t dxl1_present_position = 0;
		int32_t dxl2_present_position = 0;
		int32_t dxl3_present_position = 0;
		int32_t dxl1_present_speed = 0;
		int32_t dxl2_present_speed = 0;
		int32_t dxl3_present_speed = 0;

		// Add motors to the groupSyncRead (for read_dynamixel_position())
		dxl_addparam_result = groupSyncRead.addParam(1);
		dxl_addparam_result = groupSyncRead.addParam(2);
		dxl_addparam_result = groupSyncRead.addParam(3);

		// Get present position values
		dxl1_present_position = groupSyncRead.getData(1, ADDR_MX_PRESENT_POSITION, 4);
		dxl2_present_position = groupSyncRead.getData(2, ADDR_MX_PRESENT_POSITION, 4);
		dxl3_present_position = groupSyncRead.getData(3, ADDR_MX_PRESENT_POSITION, 4);
		double joint1_wrapped = std::fmod(0.001534363 * dxl1_present_position, 6.283185307179586); // Converting bits to rads, making 0 rad be when the arm joint is extended, and wrapping to [-pi,pi)
		if (joint1_wrapped < 0)
			joint1_wrapped += 6.283185307179586;
		*JOINT1_POS_RAD = joint1_wrapped - 3.14159;
		double joint2_wrapped = std::fmod(0.001534363 * dxl2_present_position, 6.283185307179586); // Converting bits to rads, making 0 rad be when the arm joint is extended, and wrapping to [-pi,pi)
		if (joint2_wrapped < 0)
			joint2_wrapped += 6.283185307179586;
		*JOINT2_POS_RAD = joint2_wrapped - 3.14159;
		double joint3_wrapped = std::fmod(0.001534363 * dxl3_present_position, 6.283185307179586); // Converting bits to rads, making 0 rad be when the arm joint is extended, and wrapping to [-pi,pi)
		if (joint3_wrapped < 0)
			joint3_wrapped += 6.283185307179586;
		*JOINT3_POS_RAD = joint3_wrapped - 3.14159;

		// Get present velocity values
		dxl1_present_speed = groupSyncRead.getData(1, ADDR_MX_PRESENT_SPEED, 4);
		dxl2_present_speed = groupSyncRead.getData(2, ADDR_MX_PRESENT_SPEED, 4);
		dxl3_present_speed = groupSyncRead.getData(3, ADDR_MX_PRESENT_SPEED, 4);
		*JOINT1_SPEED_RAD = 0.023981131017500 * dxl1_present_speed; // Converting bits to rad/s
		*JOINT2_SPEED_RAD = 0.023981131017500 * dxl2_present_speed; // Converting bits to rad/s
		*JOINT3_SPEED_RAD = 0.023981131017500 * dxl3_present_speed; // Converting bits to rad/s

	}

**Note here**, the encoder read function is very slow and can cause the platform to malfunction when reading more then one encoder. It is preferable to log the PhaseSpace provided joint positions, from which the joint angles can be extracted.

# Simulink Code
The use of the arm blocks is already covered in [another section](https://github.com/Carleton-SRCL/SPOT/wiki/Arm-Specific-Software) of the wiki, but recall that there can only be ONE initialization block per diagram:

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/DYN_1.png)

There can be multiple copies of the "move" functions, as long as they are not running concurrently:

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/DYN_2.png)