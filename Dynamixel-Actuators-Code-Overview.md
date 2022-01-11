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

This driver block has three scalar inputs: u1, u2, and u3. These correspond to the shoulder, elbow, and wrist actuator respectively. These inputs are the desired joint angles in radians.

# Source Code
The source code for the Dynamixel actuators is located in dynamixel_functions.cpp, located in the _src_ folder. All functions for all currently available capabilities are located in this file. These functions allow for the following control and data collection:

* initialize_dynamixel_position_control() - Initialize for position control (desired angle as an input).
* initialize_dynamixel_speed_control() - Initialize for speed control (desired angular velocity as an input).
* initialize_dynamixel_PWM_control() - Initialize for pulse-width-modulation control (using a PWM signal as an input).
* initialize_dynamixel_special_control() - Initialize for mixed control (desired current as an input to shoulder and elbow, desired position as an input to the wrist).
* initialize_dynamixel_current_control() - Initialize for current control (desired torque - which is proportional to current - as an input).
* initialize_dynamixel_arm_gripper_control() - Initialize tendon driven gripper for position control (desired angle as an input).


