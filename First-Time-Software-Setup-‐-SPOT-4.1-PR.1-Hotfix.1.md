> [!WARNING]
> **The software will only work on MATLAB 2024b**. 
> **This guide is intended for SPOT 4.1 Pre-Release.1 Hotfix.1 and will not apply for any previous versions**.

The SPOT software can be downloaded and used on any Window 10/11 machine running MATLAB 2024b. Setup is straightforward. You have two options for downloading the software. For most people, downloading the software from the release page is ideal:

1. Navigate to the SPOT releases page (https://github.com/Carleton-SRCL/SPOT/releases), and find [SPOT 4.1.0 Pre-Release.1](https://github.com/Carleton-SRCL/SPOT/releases/tag/4.1.0-prerelease.1):


***

![image](https://github.com/user-attachments/assets/3305f4ef-37cf-462a-829f-04df50451e90)


***

Once you follow the link, you'll need to click on the **Download** button as shown:

<img width="400" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/2b835160-8949-4a0f-be6a-9883bfefcc92">

2. Once downloaded, unzip the folder:

<img width="516" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/be0f45a4-3e52-4e94-ae27-ac98e2fbad6b">

Inside the extracted folder, you'll see another folder called `SPOT`. This is the main working folder, and you'll want to copy and paste this into whatever directory you want - we recommend the `Documents` directory. Once pasted, rename the SPOT folder and give it a unique name - we recommend "FirstNameLastName-SPOT". 

<img width="637" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/c4fc99f7-b4b0-47b5-84ee-e3c422cc2137">

If you prefer to create a fork and work from GitHub (which can make version control a breeze), read through and follow the GitHub forking guide (or watch the video guide for creating a fork: https://youtu.be/Vu77edOiv6o). A written guide for creating and updating a fork can be found here:

* [Creating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Creating-a-Fork)
* [Updating a Fork](https://github.com/Carleton-SRCL/SPOT/wiki/Updating-a-Fork)

Note that the pre-release is located on it's on development branch. When following the guides you will need to ensure that you have selected the correct branch:

![image](https://github.com/user-attachments/assets/1f4ed68b-d96b-4d25-bdfe-38f4ab041e5b)

If you are going through a first time setup on your own personal computer, please follow the steps below. If you are using the lab computer, then MATLAB should already be installed with the right software and you can skip the rest of this guide.

3. Ensure MATLAB has been installed, and ensure that all toolboxes are installed (Carleton University provides all toolboxes to students and faculty for free! Follow the instructions at: https://carleton.ca/its/all-services/computers/site-licensed-software/).

4. Open MATLAB and navigate to the "Home" tab; once there, under the "Environment" sub-header, click on "Add-Ons".

5. Once open, use the "Search for add-ons" function to locate and install the "MATLAB Coder Support Package for NVIDIA Jetson and NVIDIA DRIVE Platforms". 

![image](https://github.com/user-attachments/assets/fc7bea5c-8991-4b2f-bada-7eae3564ebb5)

6. If MATLAB and the required add-on have been installed, you can setup the custom Simulink library. This step is **only required if you are using a personal computer - do not do it on the lab computer**.

* In MATLAB, navigate to your personal branch of the SPOT repository.
* Right click on Custom_Library and select "Add to Path" and "Selected Folders and Subfolders".

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/7e35d085-4ee9-44f0-a40a-5b2ebc871d5d)

7. At this point you have successfully added the SPOT custom Simulink blocks to your library. To confirm it was done correctly, open a new instance of Simulink by typing "simulink" into the MATLAB Command Window or by using the Simulink button in the "Home" tab.

8. For testing, you can open a blank model. Under the "Simulation" tab, select "Library Browser". 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/a6f2a33a-f38a-41d3-a214-731fa97c8e68)

9. Once the browser is open, press F5 to refresh the library. If you scroll down, you should find the "SPOT Custom Library":

![SPOT Custom Lib](https://github.com/Carleton-SRCL/SPOT/assets/68435427/75b45db1-36cb-4456-9434-a281388d133a)

If you are settings up a fresh platform computer (NVIDIA Jetson), move on to [setting up an NVIDIA Jetson](https://github.com/Carleton-SRCL/SPOT/wiki/reComputer-J2021-(Jetson-Xavier-NX)-Initial-Setup). Otherwise, it's time to run your [first simulation](https://github.com/Carleton-SRCL/SPOT/wiki/Running-a-Simulation).

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
