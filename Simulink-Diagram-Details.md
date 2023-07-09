## Introduction

This wiki page will provide some additional details on how the Simulink diagram `Template_v4_00_2023a_Jetson.slx` works. This page will be useful for anyone who wants to design an experiment or expand the template for their own purposes.

## General Overview

The template file can be sub-divided into 7 different sections. These are:

### Experiment Loop

The `Experiment Loop` is where most users will make changes. This contains the control laws for all platforms, with the exception of the robotic manipulator. This section is a large If-Else-Action loop; each If-Action subsystem is activated based on the phase durations that the user set up in the GUI. So, Phase #0 starts at `t = 0 s` and stops at `t = Phase0_End`. There are 6 phases that a user can modify in this section of the code, as shown:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/7e12397d-7b31-4656-a851-c5019153b99f)

The phases are:

* Phase #0: This phase is used to wait for data from the ground truth system.
* Phase #1: This short phase is used to turn on the flotation.
* Phase #2: During this phase, the platforms will all move to their `initial` locations using PD controllers.
* Phase #3: This is the main experiment phases. User cannot directly edit the duration of this phase, and are instead required to edit the 4 sub-phases. Users can add sub-phases if desired, but will have to circumvent the use of the GUI to do so - this is generally reserved for more advanced users.
* Phase #4: During this phase, the platforms will all move to their `home` locations using PD controllers.
* Phase #5: During this phase, the platforms will hold their `home` positions.

When you open a phase If-Action subsystem regardless of phase you will be presented with the following:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/ee99a193-67a9-4550-98ac-df114e3fceb5)

Here we have another set of If-Action statements. This time, the code is checking if this is EITHER a simulation (in which case all of the subsystems are activated) or in the case where it is NOT a simulation, which platform (RED, BLACK or BLUE) is the code running on. Inside each of the `Change XXX Behavior` you'll find platform specific commands. The code for phase #0 is not complex - all it does is ensure that the pucks are off and that no forces are being commanded to the platforms.

Moving back to the root of the diagram, we can take a look at Phase #2 (Phase #1 is the same as Phase #0, except that the pucks are turned on to allow the platforms to float). Phase #2 contains the code that controls the platforms during the `Move to Initial Location` phase. Navigating to `Change RED Behavior` as an example, we can see that RED is being controlled by a PD controller, with the goal positions having been defined in the GUI.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/7cfacce3-5039-4d76-980e-ce72280a8b0e)

In this section you will also see the control law for the robotic manipulator. 

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/bedf0ac8-a034-480c-bbd2-f93d24d6b49a)

This section of the code is only active if the user has opted to include the manipulator in the simulations (via the GUI). If the `ARM` is being simulated, then the following code is also executed:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/d757d2b4-2c04-490a-b07c-1e7f5994003f)

This particular logic essentially does one of two things: if this is an experiment, then the desired joint angles are passed through directly to the actuator position controller; if this is a simulation, then the desired joint angles are passed to a PD position controller. At the moment, this PD controller is not equivalent to the one in the Dynamixel actuators, so don't expect identical behavior.

[IN PROGRESS]



