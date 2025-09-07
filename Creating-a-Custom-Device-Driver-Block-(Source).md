A device driver is a special form of MATLAB System Block. This block generates custom C or C++ device driver code when it is deployed to the destination hardware board. These driver blocks allow users to easily develop code to access hardware board features. They allow you to directly write code in C++ or C and use existing APIs, which are then accessed by the MATLAB System Block. An added benefit of these types of blocks is that you can also write an equivalent MATLAB function that will run during any simulations when the C/C++ code can't be used.

Developing a device driver block falls into two categories: 
* Source blocks, which can read data from the destination hardware for further use in the Simulink diagram;
* Sink blocks, which can take data from the Simulink diagram and pass it along to the destination hardware;

This guide will cover the development of a source block, which is also referred to a "digital read" block by MathWorks. To demonstrate this process, we will develop a simple block that can read a text file located on the Raspberry Pi:

# Driver Folder Structure
The folder structure for a device driver block contains the following:
* A System Object file;
* A _src_ folder;
* An _include_ folder;

These can be manually created by the user, or the user can run this simple command in the MALTAB command prompt to automatically create the folder structure, where the string 'my_driver' can be replaced with the name of your custom function. For our example, let's use:

    codertarget.createDriverProject('readpi_file')

For this example, you can delete the "Sink" file. 

# Writing Source Code

Next, create a new MATLAB file and write the following code, which reads the contents of a file called "WhoAmI.txt" and prints the content to Simulink:

    #include <iostream>
    #include <iomanip>
    #include <fstream>

    #include "readpi_header.h"
    using namespace std;

    double whoAmI()
    {
       double platformID = 0;
       std::idstream whoAmI_textFile("/home/pi/ExperimentSoftware/WhoAmI.txt");
       whoAmI_textFile >> platformID;
       return platformID;
    }

Save the file as _readpi_source.cpp_, and move the file to the _src_ folder. 

# Writing Header Code

Now, create another new MATLAB file and copy the following code. This will be the header file:

    #include "rtwtypes.h"

    double whoAmI();

Then, save the file as _readpi_header.h_ and move it to the _include_ folder. 

# Coding a System Object 

We will now return to the top level of the folder structure and rename the _Source.m_ file. We will instead name it _readpi.m_; once it's been renamed, open the file. In this file, you'll need to rename everything that had "Source" in it with the name of your file, which is now "readpi". The code should now look like this:

    classdef readpi < realtime.internal.SourceSampleTime ...
           & coder.ExternalDependency ...
           & matlab.system.mixin.Propagates ...
           & matlab.system.mixin.CustomIcon
       %
       % System object template for a source block.
       % 
       % This template includes most, but not all, possible properties,
       % attributes, and methods that you can implement for a System object in
       % Simulink.
       %
       % NOTE: When renaming the class name readpi, the file name and
       % constructor name must be updated to use the class name.
       %
       
       % Copyright 2016-2018 The MathWorks, Inc.
       %#codegen
       %#ok<*EMCA>
       
       properties
           % Public, tunable properties.
       end
       
       properties (Nontunable)
           % Public, non-tunable properties.
       end
       
       properties (Access = private)
           % Pre-computed constants.
       end
       
       methods
           % Constructor
           function obj = readpi(varargin)
               % Support name-value pair arguments when constructing the object.
               setProperties(obj,nargin,varargin{:});
           end
       end
       
       methods (Access=protected)
           function setupImpl(obj) %#ok<MANU>
               if isempty(coder.target)
                   % Place simulation setup code here
               else
                   % Call C-function implementing device initialization
                   % coder.cinclude('source.h');
                   % coder.ceval('source_init');
               end
           end
           
           function y = stepImpl(obj)   %#ok<MANU>
               y = double(0);
               if isempty(coder.target)
                   % Place simulation output code here
               else
                   % Call C-function implementing device output
                   %y = coder.ceval('source_output');
               end
           end
           
           function releaseImpl(obj) %#ok<MANU>
               if isempty(coder.target)
                   % Place simulation termination code here
               else
                   % Call C-function implementing device termination
                   %coder.ceval('source_terminate');
               end
           end
       end
       
       methods (Access=protected)
           %% Define output properties
           function num = getNumInputsImpl(~)
               num = 0;
           end
           
           function num = getNumOutputsImpl(~)
               num = 1;
           end
           
           function flag = isOutputSizeLockedImpl(~,~)
               flag = true;
           end
           
           function varargout = isOutputFixedSizeImpl(~,~)
               varargout{1} = true;
           end
           
           function flag = isOutputComplexityLockedImpl(~,~)
               flag = true;
           end
           
           function varargout = isOutputComplexImpl(~)
               varargout{1} = false;
           end
           
           function varargout = getOutputSizeImpl(~)
               varargout{1} = [1,1];
           end
           
           function varargout = getOutputDataTypeImpl(~)
               varargout{1} = 'double';
           end
           
           function icon = getIconImpl(~)
               % Define a string as the icon for the System block in Simulink.
               icon = 'readpi';
           end    
       end
       
       methods (Static, Access=protected)
           function simMode = getSimulateUsingImpl(~)
               simMode = 'Interpreted execution';
           end
           
           function isVisible = showSimulateUsingImpl
               isVisible = false;
           end
       end
       
       methods (Static)
           function name = getDescriptiveName()
               name = 'readpi';
           end
           
           function b = isSupportedContext(context)
               b = context.isCodeGenTarget('rtw');
           end
           
           function updateBuildInfo(buildInfo, context)
               if context.isCodeGenTarget('rtw')
                   % Update buildInfo
                   srcDir = fullfile(fileparts(mfilename('fullpath')),'src'); %#ok<NASGU>
                   includeDir = fullfile(fileparts(mfilename('fullpath')),'include');
                   addIncludePaths(buildInfo,includeDir);
                   % Use the following API's to add include files, sources and
                   % linker flags
                   %addIncludeFiles(buildInfo,'source.h',includeDir);
                   %addSourceFiles(buildInfo,'source.c',srcDir);
                   %addLinkFlags(buildInfo,{'-lSource'});
                   %addLinkObjects(buildInfo,'sourcelib.a',srcDir);
                   %addCompileFlags(buildInfo,{'-D_DEBUG=1'});
                   %addDefines(buildInfo,'MY_DEFINE_1')
               end
           end
       end
    end
   
The next step is to edit this object file. This can appear intimidating, but the structure is actually quite well laid out. These sections:

       properties
           % Public, tunable properties.
       end
       
       properties (Nontunable)
           % Public, non-tunable properties.
       end
       
       properties (Access = private)
           % Pre-computed constants.
       end

Allows you to create different types of constants that you can send to your generated code. The first block are parameters that will show up as "editable" when you open the block in Simulink. The second block is identical to the first one, but the parameters can only be viewed in Simulink, not edited. The last block contains any constants that the user should never see or change. These sections:

       methods (Access=protected)
           function setupImpl(obj) %#ok<MANU>
               if isempty(coder.target)
                   % Place simulation setup code here
               else
                   % Call C-function implementing device initialization
                   % coder.cinclude('source.h');
                   % coder.ceval('source_init');
               end
           end
           
           function y = stepImpl(obj)   %#ok<MANU>
               y = double(0);
               if isempty(coder.target)
                   % Place simulation output code here
               else
                   % Call C-function implementing device output
                   %y = coder.ceval('source_output');
               end
           end
           
           function releaseImpl(obj) %#ok<MANU>
               if isempty(coder.target)
                   % Place simulation termination code here
               else
                   % Call C-function implementing device termination
                   %coder.ceval('source_terminate');
               end
           end
       end

Contain the most critical functions: **setupImpl**, **stepImpl**, and **releaseImpl**. The first block will contain any functions that should only be run once during the initialization of the diagram. For example, this could be the function that opens a UDP communication port. The second block contains the functions that will be run once every time step. In our case, that will be the function we created that will read the contents of the WhoAmI text file. The last block contains functions that should only be run once when the Simulink diagram is terminated. For example, this could be a function that closes a UDP communication port. In this example, we will not need any setup or release functions.  To call the function we created, add the following code to the step block:

           function y = stepImpl(obj)   %#ok<MANU>
               y = double(0); 
               if isempty(coder.target)
                   % Place simulation output code here
               else
                   % Call C-function implementing device output
		       coder.cinclude('readpi_header.h');
		       y = coder.ceval('whoAmI');
               end
           end

# Changing Block Outputs

You will also need to confirm that you have set the correct number of inputs and outputs for your function. In this case, we will only have one output from the block, but to add more outputs navigate to the following code block:

       methods (Access=protected)
           %% Define output properties
           function num = getNumInputsImpl(~)
               num = 0;
           end
           
           function num = getNumOutputsImpl(~)
               num = 1;
           end
           
           function flag = isOutputSizeLockedImpl(~,~)
               flag = true;
           end
           
           function varargout = isOutputFixedSizeImpl(~,~)
               varargout{1} = true;
           end
           
           function flag = isOutputComplexityLockedImpl(~,~)
               flag = true;
           end
           
           function varargout = isOutputComplexImpl(~)
               varargout{1} = false;
           end
           
           function varargout = getOutputSizeImpl(~)
               varargout{1} = [1,1];
           end
           
           function varargout = getOutputDataTypeImpl(~)
               varargout{1} = 'double';
           end
           
           function icon = getIconImpl(~)
               % Define a string as the icon for the System block in Simulink.
               icon = 'readpi';
           end    
       end

Change the number of outputs in the **getOutputSizeImpl(~)** function, like so:

           function varargout = getOutputSizeImpl(~)
               varargout{1} = [1,13];
           end

This would tell the code to expect a vector of 13 outputs. You can also have the block output the variables independently (not in a vector). Here is an example code snippet with 6 individual outputs:

    methods (Access=protected)
        %% Define output properties
        function num = getNumInputsImpl(~)
            num = 0;
        end
        
        function num = getNumOutputsImpl(~)
            num = 6;
        end
        
        function flag = isOutputSizeLockedImpl(~,~)
            flag = true;
        end
        
        function varargout = isOutputFixedSizeImpl(~,~)
            varargout{1} = true;
            varargout{2} = true;
            varargout{3} = true;
            varargout{4} = true;
            varargout{5} = true;
            varargout{6} = true;
        end
        
        function flag = isOutputComplexityLockedImpl(~,~)
            flag = true;
        end
        
        function varargout = isOutputComplexImpl(~)
            varargout{1} = false;
            varargout{2} = false;
            varargout{3} = false;
            varargout{4} = false;
            varargout{5} = false;
            varargout{6} = false;
        end
        
        function varargout = getOutputSizeImpl(~)
            varargout{1} = [1,1];
            varargout{2} = [1,1];
            varargout{3} = [1,1];
            varargout{4} = [1,1];
            varargout{5} = [1,1];
            varargout{6} = [1,1];
        end
        
        function varargout = getOutputDataTypeImpl(~)
            varargout{1} = 'double';
            varargout{2} = 'double';
            varargout{3} = 'double';
            varargout{4} = 'double';
            varargout{5} = 'double';
            varargout{6} = 'double';
        end
        
        function icon = getIconImpl(~)
            % Define a string as the icon for the System block in Simulink.
            icon = 'ReadArm_Position_Rates';
        end    
    end

Note that when the outputs are no longer a vector, the step function will also need to be changed, like so:

        function [y1, y2, y3, y4, y5, y6] = stepImpl(obj)
            
            y1  = double(0);
            y2  = double(0);
            y3  = double(0);
            y4  = double(0);
            y5  = double(0);
            y6  = double(0);

            if isempty(coder.target)
                % Place simulation output code here
            else

            end

# Editing the Build Information

The last thing you'll need to do is add the paths for the source and include directories, which is located in the last block of code:

       methods (Static)
           function name = getDescriptiveName()
               name = 'readpi';
           end
           
           function b = isSupportedContext(context)
               b = context.isCodeGenTarget('rtw');
           end
           
           function updateBuildInfo(buildInfo, context)
               if context.isCodeGenTarget('rtw')
                   % Update buildInfo
                   srcDir = fullfile(fileparts(mfilename('fullpath')),'src'); %#ok<NASGU>
                   includeDir = fullfile(fileparts(mfilename('fullpath')),'include');
                   addIncludePaths(buildInfo,includeDir);
                   % Use the following API's to add include files, sources and
                   % linker flags
                   %addIncludeFiles(buildInfo,'source.h',includeDir);
                   %addSourceFiles(buildInfo,'source.c',srcDir);
                   %addLinkFlags(buildInfo,{'-lSource'});
                   %addLinkObjects(buildInfo,'sourcelib.a',srcDir);
                   %addCompileFlags(buildInfo,{'-D_DEBUG=1'});
                   %addDefines(buildInfo,'MY_DEFINE_1')
               end
           end
       end

The default code should have the main include and src directories already defines, don't change this unless you have changed the structure of the device driver. This is also the code section where you would add any links for custom API; for example here is the build information for the Dynamixel actuators:

    methods (Static)
        function name = getDescriptiveName()
            name = 'ReadArm_Position_Rates';
        end
        
        function b = isSupportedContext(context)
            b = context.isCodeGenTarget('rtw');
        end
        
        function updateBuildInfo(buildInfo, context)
            if context.isCodeGenTarget('rtw')
                
                % Update buildInfo
                srcDir = fullfile(fileparts(mfilename('fullpath')),'src');
                includeDir = fullfile(fileparts(mfilename('fullpath')),'include');
                addIncludePaths(buildInfo,includeDir);
                
                % Add all SOURCE files for compiling robotis software
                addSourceFiles(buildInfo,'protocol2_packet_handler.cpp', srcDir);
                addSourceFiles(buildInfo,'protocol1_packet_handler.cpp', srcDir);
                addSourceFiles(buildInfo,'port_handler_windows.cpp', srcDir);
                addSourceFiles(buildInfo,'port_handler_mac.cpp', srcDir);
                addSourceFiles(buildInfo,'port_handler_linux.cpp', srcDir);
                addSourceFiles(buildInfo,'port_handler_arduino.cpp', srcDir);
                addSourceFiles(buildInfo,'port_handler.cpp', srcDir);
                addSourceFiles(buildInfo,'packet_handler.cpp', srcDir);
                addSourceFiles(buildInfo,'group_sync_write.cpp', srcDir);
                addSourceFiles(buildInfo,'group_sync_read.cpp', srcDir);
                addSourceFiles(buildInfo,'group_bulk_write.cpp', srcDir);
                addSourceFiles(buildInfo,'group_bulk_read.cpp', srcDir);
                addSourceFiles(buildInfo,'dynamixel_functions.cpp', srcDir);
                
                % Add all INCLUDE files for compiling robotis software
                addIncludeFiles(buildInfo,'protocol2_packet_handler.h',includeDir);
                addIncludeFiles(buildInfo,'protocol1_packet_handler.h',includeDir);
                addIncludeFiles(buildInfo,'port_handler_windows.h',includeDir);
                addIncludeFiles(buildInfo,'port_handler_mac.h',includeDir);
                addIncludeFiles(buildInfo,'port_handler_linux.h',includeDir);
                addIncludeFiles(buildInfo,'port_handler.h',includeDir);
                addIncludeFiles(buildInfo,'packet_handler.h',includeDir);
                addIncludeFiles(buildInfo,'group_sync_write.h',includeDir);
                addIncludeFiles(buildInfo,'group_sync_read.h',includeDir);
                addIncludeFiles(buildInfo,'group_bulk_write.h',includeDir);
                addIncludeFiles(buildInfo,'group_bulk_read.h',includeDir);
                addIncludeFiles(buildInfo,'dynamixel_sdk.h',includeDir);
                addIncludeFiles(buildInfo,'port_handler_arduino.h',includeDir);
                addIncludeFiles(buildInfo,'dynamixel_functions.h',includeDir)
                
                %addLinkFlags(buildInfo,{'-lSource'});
                %addLinkObjects(buildInfo,'sourcelib.a',srcDir);
                %addCompileFlags(buildInfo,{'-D_DEBUG=1'});
                %addDefines(buildInfo,'MY_DEFINE_1')
            end
        end
    end

At this point, you have created all the code required! The final step is to bring this code into MATLAB. Simply open a Simulink diagram, and drag in a MATLAB System block. Either drag and drop your System Object into the block, or click on the Simulink block and manually locate it. 

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
