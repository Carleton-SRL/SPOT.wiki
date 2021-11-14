If the float platform/thruster validation/clean shutdown programs appear to not be functional, or you are setting up a new PC or Raspberry Pi, these steps are required to ensure basic spot functionality. 

1. Open MATLAB 2020a and go to your SPOT fork. Navigate to \SPOT\Useful_Code\\; this folder contains, as it says, useful code for SPOT. 

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/dpsf_1.png)

2. In order for the float commands to work from the SPOT GUI, the FloatPlatform Simulink model must be compiled. Open the \FloatPlatform\\ folder and then open the FloatPlatform.slx diagram. 

3. Under the Hardware tab, open the Hardware Settings. Navigate to the Hardware Implementation section and expand the Target Hardware resources. Ensure that under Board Parameters, the Device Address matches the IP address of the platform you wish to deploy to (for RED, it is 192.168.0.100, and for BLACK it is 192.168.0.101). Set the username and password ("pi" and "raspberry" by default).

4. Under Build options, set the Build action to be "Build", and the "Build directory" to be /home/pi/ExperimentSoftware/. Note that the Hardware board must be set to Raspberry Pi for these options to appear (it should already be selected when opening FloatPlatform.slx).

5. Save the settings, and close the Hardware Settings. Under the Hardware tab in Simulink, click the Build button (ensure that the Raspberry Pi is turned on). This should build and deploy the float code to the platform, and you should be able to turn the pucks on and off from the SPOT GUI.

This process must be repeated for all platforms. Furthermore, the Validate Thrusters program and the Clean Shutdown program must both be compiled and deployed before any experiments can take place. These diagrams are located under \ValidateThrusters\\ and \CleanShutdown\\, respectively. Note that in the case of the thruster validation programs, Run_Initializer.m must be run first, and then the normal compilation procedure can occur. Ensure that ValidateThrustersBLACK is deployed to BLACK and ValidateThrustersRED is deployed to RED.


