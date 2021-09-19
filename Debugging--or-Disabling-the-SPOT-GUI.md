# Context

In a perfect world, the graphical user interface for SPOT would never fail, and would be portable across MATLAB versions. Unfortunately, this is not the case. Though it is possible for a GUI developed in one version to be ported to a newer version, it is unlikely to work (for example using the 3.07 GUI in MATLAB 2021a will result in an error around the _.cla_ property for the animation panel...).

# How to Debug

If you need to debug the GUI, it is exactly like any other script. Simply double click on _GUI_v3_0X.mlapp_ and it will open the App Designer:

![App Designer](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/app_designer.png)

By default, the designer will open on the "Design View", to see the actual code navigate to the "Code View". You can then scroll throughout to find the desired function. Note, that you can also navigate to a function directly in the "Design View" by right clicking on a button, clicking on "Callbacks", and then "Go to ___ callback". This will bring you directly to the code that is executed when that GUI function (button, menu option, etc.) is clicked:

![GUI Callbacks](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_callbacks.png)

To actually debug the GUI, you can simply click on the left hand side (see below) to place a debug stop point, the same way you would for any other MATLAB script or function:

![GUI Debug](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_debug.png)

When you next execute that code, you will enter debug mode. Note that the GUI is considered it's own function, so you will only see variables created by the GUI in the workspace (in other words, if you had a variable present before debugging, it will not show up when the debugger is pausing within the GUI code). 

# Manually Executing Simulations and Experiments

Sometimes the GUI is just not versatile enough, and it's desirable to run a simulation or an experiment manually. This is completely possible. First, comment out the command to run the GUI in _Run_Initializer.m_:

![GUI Disable](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/gui_disable.png)

You'll now have to set the remaining run-time parameters manually in Simulink. Don't worry, it's not that bad! First, open the Simulink diagram (in this example, _Template_v3_07_2020a.slx_).
