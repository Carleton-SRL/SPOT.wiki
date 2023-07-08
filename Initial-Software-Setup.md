The SPOT software can be downloaded and used on any Window 10/11 machine running MATLAB 2023a. Setup is straightforward. You have two options for downloading the software. For most people, downloading the software from the release page is ideal:

1a. Navigate to the SPOT releases page (https://github.com/Carleton-SRCL/SPOT/releases), and find the latest release. You can click on the hyperlink for the latest release, which will bring you to a Dropbox where you can download the latest stable release:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/28a0afca-37b6-47b8-940b-48a074ca50c6)

1b. Once downloaded, unzip the folder and give it a name - we recommend "FirstNameLastName-SPOT". Place this folder wherever you want - we recommend the Documents folder:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/50d60a89-f316-4063-80e6-50659efa4c0f)

If you prefer to create a fork and work from GitHub (which can make version control a breeze), read through and follow the GitHub forking guide (or watch the video guide for creating a fork: https://youtu.be/Vu77edOiv6o). A written guide for creating and updating a fork can be found here:

* [Creating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Fork)
* [Updating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Updating-a-Fork)

2. If you are going through a first time setup on your own personal computer, please follow the steps below. If you are using the lab computer, then MATLAB should already be installed with the right software and you can skip to step 3.

2a. Ensure MATLAB has been installed, and ensure that all toolboxes are installed (Carleton University provides all toolboxes to students and faculty for free! Follow the instructions at: https://carleton.ca/its/all-services/computers/site-licensed-software/).

2b. Open MATLAB and navigate to the "Home" tab; once there, under the "Environment" sub-header, click on "Add-Ons".

2c. Once open, use the "Search for add-ons" function to locate and install the "MATLAB Coder Support Package for NVIDIA Jetson and NVIDIA DRIVE Platforms". 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/b4e68dd3-0dff-48ac-bc92-a8f8c010840d)

3. If MATLAB and the required add-on have been installed, you can setup the custom Simulink library.

* In MATLAB, navigate to your personal branch of the SPOT repository.
* Right click on Custom_Library and select "Add to Path" and "Selected Folders and Subfolders".

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/23e294de-eb44-4703-af6c-02e6e50b5e31)

4. At this point you have successfully added the SPOT custom Simulink blocks to your library. To confirm it was done correctly, open a new instance of Simulink by typing "simulink" into the MATLAB Command Window or by using the Simulink button in the "Home" tab.

5. For testing, you can open a blank model. Under the "Simulation" tab, select "Library Browser". 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/a6f2a33a-f38a-41d3-a214-731fa97c8e68)

6. Once the browser is open, press F5 to refresh the library. If you scroll down, you should find the "SPOT Custom Library":

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/assets/68435427/75b45db1-36cb-4456-9434-a281388d133a)

If you are settings up a fresh platform computer (NVIDIA Jetson), move on to [setting up an NVIDIA Jetson](https://github.com/Carleton-SRCL/SPOT/wiki/reComputer-J2021-(Jetson-Xavier-NX)-Initial-Setup). Otherwise, it's time to run your [first simulation](https://github.com/Carleton-SRCL/SPOT/wiki/Running-a-Simulation).
