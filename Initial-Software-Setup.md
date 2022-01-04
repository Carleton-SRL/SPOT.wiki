The SPOT software can be downloaded and used on any Window 10 machine running MATLAB 2020a. Setup is straightforward:

1. Read through and follow the GitHub forking guide (or watch the video guide for creating a fork: https://youtu.be/Vu77edOiv6o):

* [About Branches & Forks](https://github.com/Carleton-SRCL/SPOT/wiki/About-Branches-&-Forks)
* [Creating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Fork)
* [Updating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Updating-a-Fork)
* [Creating a Pull Request (Fork)](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Pull-Request-(Fork))

3. Ensure MATLAB has been installed, and ensure that all toolboxes are installed (Carleton University provides all toolboxes to students and faculty for free! Follow the instructions at: https://carleton.ca/its/all-services/computers/site-licensed-software/matlab-students/).
4. Open MATLAB and navigate to the "Home" tab; once there, under the "Environment" sub-header, click on "Add-Ons".
5. Once open, use the "Search for add-ons" function to locate and install the "Simulink Support Package for Raspberry Pi Hardware". After installation, it will ask if you want to setup the Raspberry Pi OS. Select the "Setup Later" option, as this is not required (unless one of the Raspberry Pi's has failed and has been replaced).
6. Once the add-on has been installed, the SPOT software must be setup:

* In MATLAB, navigate to your personal branch of the SPOT repository.
* Right click on Custom_Library and select "Add to Path" and "Selected Folders and Subfolders".

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/AddToPath.png)

* Under the MATLAB "Home" tab, in "Environment", select "Set Path". You should see that several folders and subfolders are now on the MATLAB search path. Ensure that you click "Save", and then "Close".

7. At this point you should have successfully added the SPOT custom Simulink blocks to your library! To confirm it was done correctly, open a new instance of Simulink by typing "simulink" into the MATLAB Command Window.
8. For testing, you can open a blank model. Under the "Simulation" tab, select "Library Browser". 

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/LibBrowser.png)

9. Once the browser is open, press F5 to refresh the library. If you scroll down, you should find the "SPOT Custom Library":

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/SpotCustomLib.png)

Congratulations! You've set up the SPOT software on your own PC. If you are settings up a new Raspberry Pi, move on to [setting up Raspberry Pi hardware](https://github.com/Carleton-SRCL/SPOT/wiki/Raspberry-Pi-Hardware-Setup). Otherwise, it's time to run your [first simulation](https://github.com/Carleton-SRCL/SPOT/wiki/Running-a-Simulation).
