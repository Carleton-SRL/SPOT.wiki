# Introduction

To ensure any simulations of the platforms is representative of the experiment, it is important that the mass properties be correct. Generally, this step only needs to be completed when there is a significant weight change to the platform (for example, adding the robotic manipulator with a heavy gripper attachment). The mass properties that are required for an accurate simulation are:

* Spacecraft mass
* Spacecraft center of mass
* Phasespace LED positions relative to the center of mass
* Thruster locations relative to center of mass
* Spacecraft inertia

# Center of Mass, LED Locations, and Thruster Locations

The measurement of mass and the center of mass can be performed using the three point method. This technique requires three scales in the following configuration:

![Configuration for COM Measurement](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/config_for_com.png)

A free-body diagram (FBD) for this configuration would take the form:

![FBD for COM Measurement](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/fbd_for_com.png)

From this FBD, the following equations can be derived by taking the moments about A:

![](https://latex.codecogs.com/gif.latex?x%20%3D%20%5Cfrac%7B%28B&plus;C%29E%29%7D%7BW%7D)

![](https://latex.codecogs.com/gif.latex?x%20%3D%20%5Cfrac%7B%28C-B%29D%7D%7B2W%7D)

Where A, B, and C are the force readings at each corner (or in this case, the scale measurement multiplied by gravity), W is the total of all three force measurements, and D/E are distance measurements between the various scales, as shown in the free-body diagram. A visual representation of the measurements made in 2017 is shown below:

![FBD for COM Measurement](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/LED_pos_for_com.png)

From the center of mass, it is also necessary to calculate the relative distance of the thrusters to the center of mass, as well as the positions of the LEDs relative to the center of mass. A [script](https://github.com/Carleton-SRCL/SPOT/blob/main/Useful_Code/EstimateCOG/Estimate_COG.m) has been prepared and it will output all required information given the measurements from each scale:

![COG Script](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/COG_script_output.png)

It will also create the following variables in the workspace:

* thruster_dist2CG_BLACK
* thruster_dist2CG_RED

The LED positions, mass, and thruster locations must be correctly modified in your working code. This can be done as follows:

* Navigate to your working folder and open _Run_Initializer.m_.
* Scroll to approximately line 156 (labelled *Load any required required data).
* Change the parameter _model_param_ so that mass is equal to what was measured.
* Change the parameter _thruster_dist2CG_XXX_ to match the output of the script.
* Navigate to \SPOT\Custom_Library\PhaseSpase_Cameras\PHASESPACE\src\ and open _phasespace_functions.cpp_.
* Native to line 40, which contains the strings defining the positions of each LED relative to the COM. 
* Change the values to match the output of the script (unless significant weight was added, these should not change much, and the signs should not flip).

![Tracker ID Code](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/tracker_id_code.png)

**It is important to note that the script contains certain constant assumptions about the locations of the LEDs and the thrusters. If the LED or thruster positions have been significantly changed, then these constants will not longer apply and the script will print out slightly incorrect information. Ensure you have read through the script and understand it's assumptions. DO NOT USE CODE BLINDLY**.

## Inertia Measurement

Measurement of the moment of inertia can be performed using a few different techniques. One simple method is to use the reaction wheel, with known inertia, torque, and RPM, to apply a torque to the spacecraft. The angular acceleration of the spacecraft and the known applied torque can then be used to calculate the inertia via the simple equation:

![](https://latex.codecogs.com/gif.latex?%5Ctau%20%3D%20%5Calpha%20I)

Another way of measuring the inertia is the bifilar pendulum (BP) technique. This method involves suspending the rigid body at two points approximately equidistant from the center of mass, applying a torque to induce oscillations, and then measuring the frequency of said oscillations:

![BP Technique](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/BP_platform.png)

A video demonstration of the technique is also available [here](https://photos.google.com/share/AF1QipNfJT6JaXArg4jsdNeEDJND8l6JiP75N8nS3p4yscl8leAFTLd5wW7gAhIgfqgyiQ/photo/AF1QipNuVf5q6gG1Ae69QvhOEZ26Zs-wHxugczR7xO8H?key=SmpJNUhQNE05OGh2NUhSWXc0UmFkZnJVbHdGZmJ3). Once the frequency of the oscillations has been measured, the mass moment of inertia can be approximated as:

![](https://latex.codecogs.com/gif.latex?I%20%3D%20%5Cfrac%7Bmgd_%7Bc%7D%5E2%7D%7B4L_c%5Comega%5E2%7D)

Once this value has been obtained, the relevant parameter in _Run_Initializer.m_ must be changed:

* Navigate to your working folder and open _Run_Initializer.m_.
* Scroll to approximately line 156 (labelled *Load any required required data).
* Change the parameter _model_param_ so that inertia is equal to what was measured.

