To ensure any simulations of the platforms is representative of the experiment, it is important that the mass properties be correct. Generally, this step only needs to be completed when there is a significant weight change to the platform (for example, adding the robotic manipulator with a heavy gripper attachment). The mass properties that are required for an accurate simulation are:

* Spacecraft mass
* Spacecraft center of mass
* Spacecraft inertia
* Phasespace LED positions relative to the center of mass

The measurement of mass and the center of mass can be performed using the three point method. This technique requires three scales in the following configuration:

![Configuration for COM Measurement](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/config_for_com.png)

A free-body diagram (FBD) for this configuration would take the form:

![FBD for COM Measurement](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/fbd_for_com.png)

From this FBD, the following equations can be derived by taking the moments about A:

_x = (B+C) E W <sup>-1<sup>_

_y = (C-B) D (2W) <sup>-1<sup>_

