If one of the Raspberry Pi units fails and must be replaced, the following steps are required for setup (assuming that the SD card from the failed Pi can't be transferred and reused). The Pi requires additional configuration and setup steps to connect to MATLAB and Simulink.

1. Insert an empty micro SD card into the Windows 10 PC that has MATLAB 2020a and the MATLAB/Simulink Support Package for Raspberry Pi installed.
2. In MATLAB, navigate to the Add-On Manager.
3. In the Add-On Manager, start the hardware setup process by clicking the **Setup** button:

![Hardware setup](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/PiAddOnManager.png)

4. After starting, the Hardware Setup window provides instructions for configuring the support package to work with your hardware. Of note, on the Select Hardware Board page, ensure that Raspberry Pi 3 Model B is selected (unless the Pi has been upgraded):

![Select hardware](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/SelectHardwareBoard.png)

5. Follow the steps to completion and the basic setup is complete. However, there are a few additional steps specific to SPOT. First, power on the Pi with the new OS installed and complete any initialization steps. Leave the username and password as default.

6. Open the folder browser and navigate to /home/pi/. In this directory, create a new folder called /ExperimentSoftware/; this folder will contain all experiments as they are compiled.

You must now ensure that some of the [default programs required for general operation are setup properly on the new Pi](https://github.com/Carleton-SRCL/SPOT/wiki/Deploying-Basic-SPOT-Functions). 


