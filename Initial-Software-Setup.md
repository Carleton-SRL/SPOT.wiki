The SPOT software can be downloaded and used on any Window 10/11 machine running MATLAB 2023a. Setup is straightforward:

1. Read through and follow the GitHub forking guide (or watch the video guide for creating a fork: https://youtu.be/Vu77edOiv6o):

* [About Branches & Forks](https://github.com/Carleton-SRCL/SPOT/wiki/About-Branches-&-Forks)
* [Creating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Fork)
* [Updating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Updating-a-Fork)
* [Creating a Pull Request (Fork)](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Pull-Request-(Fork))

3. Ensure MATLAB has been installed, and ensure that all toolboxes are installed (Carleton University provides all toolboxes to students and faculty for free! Follow the instructions at: https://carleton.ca/its/all-services/computers/site-licensed-software/matlab-students/).
4. Open MATLAB and navigate to the "Home" tab; once there, under the "Environment" sub-header, click on "Add-Ons".
5. Once open, use the "Search for add-ons" function to locate and install the "MATLAB Coder Support Package for NVIDIA Jetson and NVIDIA DRIVE Platforms". 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/b4e68dd3-0dff-48ac-bc92-a8f8c010840d)

6. Once the add-on has been installed, the SPOT software must be setup:

* In MATLAB, navigate to your personal branch of the SPOT repository.
* Right click on Custom_Library and select "Add to Path" and "Selected Folders and Subfolders".

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/298ccba0-4b4a-4ca6-8603-3238ebcae75d)

* Under the MATLAB "Home" tab, in "Environment", select "Set Path". You should see that several folders and subfolders are now on the MATLAB search path. Ensure that you click "Save", and then "Close".

7. At this point you should have successfully added the SPOT custom Simulink blocks to your library! To confirm it was done correctly, open a new instance of Simulink by typing "simulink" into the MATLAB Command Window.
8. For testing, you can open a blank model. Under the "Simulation" tab, select "Library Browser". 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/a6f2a33a-f38a-41d3-a214-731fa97c8e68)

9. Once the browser is open, press F5 to refresh the library. If you scroll down, you should find the "SPOT Custom Library":

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/assets/68435427/75b45db1-36cb-4456-9434-a281388d133a)

Congratulations! You've set up the SPOT software on your own PC. If you are settings up a platform computer (NVIDIA Jetson), move on to [setting up an NVIDIA Jetson](https://github.com/Carleton-SRCL/SPOT/wiki/reComputer-J2021-(Jetson-Xavier-NX)-Initial-Setup). Otherwise, it's time to run your [first simulation](https://github.com/Carleton-SRCL/SPOT/wiki/Running-a-Simulation).
