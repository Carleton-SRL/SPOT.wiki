# Overview
This section of the Wiki will cover the current implementation of the code for the PhaseSpace motion tracking system. The code is located under /SPOT/Custom_Library/PhaseSpace_Cameras/PHASESPACE/.

# Device Driver
For details on how a device driver class functions, refer to the relevant Wiki. For this section, we will focus on the specific for the PhaseSpace code. The current implementation of the cameras operates on a host/client structure. What does this mean? This means that one platform is designated to be the host; the hostinitializes the cameras and receives ALL of the position data for both the HOST spacecraft and the client spacecraft(s). The host then transmits the camera data to the client(s) via UDP. Any platform can be the host when there is only one platform active. However, only the RED platform can be the HOST if there is more then one platform (for now). So, when RED and BLACK are both active, RED must be the host. This will likely change in a future update with the introduction of the third BLUE platform.

The most salient code pieces from the driver are as follows. In this code block, the PhaseSpace system is initialized at a given samplerate (as set by the user), and then the function 'stream_phasespace' is executed as each step - more on this function later. The only changes that typically need to be made by the user are the samplerate, which is done in the Run_Initializer script. In the future, when the BLUE platform is activated, this structure is likely to change.

    methods (Access=protected)
        function setupImpl(obj) 
            if isempty(coder.target)
                % Place simulation setup code here
            else
                % Call C-function implementing device initialization
                 coder.cinclude('owl.hpp');
                 coder.cinclude('phasespace_headers.h');
                 coder.ceval('initialize_phasespace',obj.platformSelection,obj.PS_SampleRate);
            end
        end
        
        function y = stepImpl(obj)
            
            y1 = double(0);
            y2 = double(0);
            y3 = double(0);
            y4 = double(0);
            y5 = double(0);
            y6 = double(0);
            y7 = double(0);
            y8 = double(0);
            y9 = double(0);
            y10 = double(0);
            y11 = double(0);
            y12 = double(0);
            y13 = double(0);
            y   = zeros(1,13,'double');

            if isempty(coder.target)
                % Place simulation output code here
            else
                
                coder.ceval('stream_phasespace',coder.ref(y1),...
                             coder.ref(y2),coder.ref(y3),coder.ref(y4),...
                             coder.ref(y5),coder.ref(y6),coder.ref(y7),...
                             coder.ref(y8),coder.ref(y9),coder.ref(y10),...
                             coder.ref(y11),coder.ref(y12),coder.ref(y13),...
                             obj.platformSelection);
                y  =[y7/obj.PS_SampleRate, y1/1000, y2/1000, y3, y4/1000, y5/1000, y6, y8/1000, y9/1000, y10/1000, y11/1000, y12/1000, y13/1000];

            end
        end
        
        function releaseImpl(obj) %#ok<MANU>
            if isempty(coder.target)
                % Place simulation termination code here
            else
                % Call C-function implementing device termination
                coder.ceval('terminate_phasespace');
            end
        end
    end

Regardless of which platforms are active, this driver will always output 13 parameters in a [1,13] vector of doubles. These are, in order:

* Time
* RED X-Position
* RED Y-Position
* RED Attitude
* BLACK X-Position
* BLACK Y-Position
* BLACK Attitude
* ARM Elbow X-Position
* ARM Elbow Y-Position
* ARM Wrist X-Position
* ARM Wrist Y-Position
* ARM End-Effector X-Position
* ARM End-Effector Y-Position




