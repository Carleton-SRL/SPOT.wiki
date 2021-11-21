A device driver is a special form of MATLAB System Block. This block generates custom C or C++ device driver code when it is deployed to the destination hardware board. These driver blocks allow users to easily develop code to access hardware board features. They allow you to directly write code in C++ or C and use existing APIs, which are then accessed by the MATLAB System Block. An added benefit of these types of blocks is that you can also write an equivalent MATLAB function that will run during any simulations when the C/C++ code can't be used.

Developing a device driver block falls into two categories: 
* Source blocks, which can read data from the destination hardware for further use in the Simulink diagram;
* Sink blocks, which can take data from the Simulink diagram and pass it along to the destination hardware;

This guide will cover the development of a source block, which is also referred to a "digital read" block by MathWorks. To demonstrate this process, we will develop a simple block that can read a text file located on the Raspberry Pi:

# Creating a Project Folder
The folder structure for a device driver block contains the following:
* A System Object file;
* A _src_ folder;
* An _include_ folder;

These can be manually create by the user, or the user can run this simple command in the MALTAB command prompt to automatically create the folder structure, where the string 'my_driver' can be replaced with the name of your custom function. For our example, let's use:

    codertarget.createDriverProject('readpi_file')

Once this command has been run, you should see the following folders:

For this example, you can delete the "Sink" file. Next, create a new MATLAB file and write the following code, which reads the contents of a file called "WhoAmI.txt" and prints the content to Simulink:

    #include <iostream>
    #include <iomanip>
    #include <fstream>

    #include "resource_headers.h"
    using namespace std;

    double whoAmI()
    {
       double platformID = 0;
       std::idstream whoAmI_textFile("/home/pi/ExperimentSoftware/WhoAmI.txt");
       whoAmI_textFile >> platformID;
       return platformID;
    }
    
