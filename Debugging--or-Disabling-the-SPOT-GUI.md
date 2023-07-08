# Context

In a perfect world, the graphical user interface for SPOT would never fail, and would be portable across MATLAB versions. Unfortunately, this is not the case. Though it is possible for a GUI developed in one version to be ported to a newer version, it is unlikely to work (for example using the 3.07 GUI in MATLAB 2021a will result in an error around the _.cla_ property for the animation panel...).

# How to Debug

If you need to debug the GUI, it is exactly like any other script. Simply double click on _GUI_v4_0_X_Main.mlapp_ (or any of the other sub-applications) and it will open the App Designer:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/b6803e1c-2633-42da-88a6-a6f1548070ac)

By default, the designer will open on the "Design View", to see the actual code navigate to the "Code View". You can then scroll throughout to find the desired function. Note, that you can also navigate to a function directly in the "Design View" by right clicking on a button, clicking on "Callbacks", and then "Go to ___ callback". This will bring you directly to the code that is executed when that GUI function (button, menu option, etc.) is clicked:

![GUI Callbacks](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_callbacks.png)

To actually debug the GUI, you can simply click on the left hand side (see below) to place a debug stop point, the same way you would for any other MATLAB script or function:

![GUI Debug](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_debug.png)

When you next execute that code, you will enter debug mode. Note that the GUI is considered it's own function, so you will only see variables created by the GUI in the workspace (in other words, if you had a variable present before debugging, it will not show up when the debugger is pausing within the GUI code). 

# Manually Executing Simulations and Experiments

Sometimes the GUI is just not versatile enough, and it's desirable to run a simulation or an experiment manually. This is completely possible. First, comment out the command to run the GUI in _Run_Initializer.m_:

![GUI Disable](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_disable.png)

You'll now have to set the remaining run-time parameters manually in Simulink. Don't worry, it's not that bad! First, open the Simulink diagram (in this example, _Template_v3_07_2020a.slx_). Inside the initialization script add the parameter _platformSelection_ and set it equal to 1-11 according the list below:

* RED Only: _platformSelection = 1_
* BLACK Only: _platformSelection = 2_
* RED + BLACK: _platformSelection = 3_
* RED + BLACK + ARM: _platformSelection = 4_
* RED + ARM: _platformSelection = 5_
* BLUE Only: _platformSelection = 6_
* BLUE + RED: _platformSelection = 7_
* BLUE + RED + BLACK: _platformSelection = 8_
* BLUE + BLACK: _platformSelection = 9_
* BLUE + RED + ARM: _platformSelection = 10_
* BLUE + RED + BLACK + ARM: _platformSelection = 11_

Inside the initialization script add the parameter _simMode_ and set it equal to 1 if you are running a **simulation** or 0 if you are running and **experiment**. Also add the parameter _WhoAmI_ and set it equal to 0 for a simulation. If running an experiment, set this variable according to the platform you are deploying code to:

* RED: _WhoAmI = 1_
* BLACK: _WhoAmI = 2_
* BLUE: _WhoAmI = 3_

This variable is a flag that tells the compiler which platform the code will be running on. If you set this incorrectly (say, you meant to deploy to BLACK but set the flag to RED), then the BLACK platform will behave as if if was the RED platform. This will cause all sorts of failures, as RED, BLACK, and BLUE all have difference CGs, LED positions, weights, etc. **DO NOT SET THIS INCORRECTLY**.

If you are running a simulation, you must set the hardware board to "None":

* In the Simulink diagram, navigate to the "SIMULATION" tab.
* Under "PREPARE" open the "Model Settings". 
* Navigate to "Hardware Implementation" and set the "Hardware Board" to "None". 
* In the "SIMULATION" tab, click on "Run".

When you want to run an experiment, you must deploy the code to each platform separately. First, define _WhoAmI_ according to the platform to which you want to deploy the code.  Next, set the hardware board to "Raspberry Pi" and correctly fill in the other options:

* In the Simulink diagram, navigate to the "SIMULATION" tab.
* Under "PREPARE" open the "Model Settings". 
* Navigate to "Hardware Implementation" and set the "Hardware Board" to "Raspberry Pi".
* In the same panel, under "Target hardware resources", there should a tab for "Board parameters". Click on it.
* Set the device address according to the platform to which you are deploying code:

RED: 192.168.0.100

BLACK: 192.168.0.101

BLUE: 192.168.0.102

* Ensure the username is "pi" and the password is "raspberry".
* Navigate to the "Build options" tab.
* Set the build action to be "Build".
* Set the build directory to be /home/pi/ExperimentSoftware/.
* Then, set the _simMode_ to 0 to indicate you are running an experiment. 

At this point you should be ready to deploy the code. Under the main "Hardware" tab in Simulink, click on the "Build" button. Once it is done building, this needs to be repeated for each platform. Remember to change _WhoAmI_ and the device address accordingly. To execute the model, use the following code:

    RED = raspberrypi('192.168.0.100','pi','raspberry');
    if isModelRunning(RED,'FloatPlatform') == true
        stopModel(RED,'FloatPlatform');   
    end  
    runModel(RED,** MODEL NAME **); % Run Model

    BLACK = raspberrypi('192.168.0.101','pi','raspberry');
    if isModelRunning(BLACK ,'FloatPlatform') == true
        stopModel(BLACK ,'FloatPlatform');   
    end  
    runModel(BLACK ,** MODEL NAME **); % Run Model

To stop the models, use the following code:

    stopModel(RED ,** MODEL NAME **); 
    stopModel(BLACK ,** MODEL NAME **); 

To retrieve data from the Raspberry Pi, use the following function:

    getFile(RED,['./ExperimentSoftware/' **MODEL NAME** '*.mat']);
    getFile(BLACK,['./ExperimentSoftware/' **MODEL NAME** '*.mat']);
                    
These functions will copy all data files that have the same name as your experiment and will import them to ground station PC.
