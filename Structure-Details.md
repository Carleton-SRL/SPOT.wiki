The SPOT platforms consist of three aluminium _decks_:
* The bottom deck has four vertical corner rods upon which the upper two decks are stacked. This deck holds the propulsion and floatation systems. Within the bottom deck (called the sub-deck in the image) the thruster solenoid valves are contained.
* The middle deck contains the avionics (power subsystem, main computer, reaction wheel, robot manipulator)
* The top deck contains sensors

Which are covered by five acrylic panels to protect the internal components and to make the platforms look super cool.

An assembly is shown below:
![Chaser subsystems](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Subsystems-1.png)

# CAD Files
The CAD files for all of the components can be found [here](https://github.com/Carleton-SRCL/SPOT/tree/main/CAD_Files)

# Engineering Drawings
The engineering drawings to manufacture the components can be found [here](https://github.com/Carleton-SRCL/SPOT/tree/main/CAD_Files/Drawings)

# Assembly instructions
An IKEA-style guide to assemble the platforms can be found [here](https://github.com/Carleton-SRCL/SPOT/blob/main/CAD_Files/Assembly%20Instructions/Assembly-Instructions.pdf)

# Docking Interface Measurements

The body frame $\mathcal{F}_B = \lbrace \vec{\mathcal{B}}_x \ \vec{\mathcal{B}}_y \ \vec{\mathcal{B}}_z  \rbrace^\top$ of a platform is defined as follows: The front face where you can access the onboard computer (the Jetson Xavier NX, for the current configuration) is the +x-axis, $\vec{\mathcal{B}}_x$. This is directly opposite the control panel, i.e., the control panel is in the -x-direction. The face with the pressure gauges (and docking interface, in the case of the chaser and target) are in the +y-axis, $\vec{\mathcal{B}}_y$. Directly upward through the top of the platform is the +z-axis, $\vec{\mathcal{B}}_z$.
![BodyFrames](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Structure-BodyFrame.png)

Male and female docking interfaces can be attached onto the chaser and target platforms, respectively. Rough measurements of the positions of the docking interfaces are provided (in cm) below:
![Measurements](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Structure-Measurements.png)

When docked, the chaser and target are oriented as shown in the figure below, with relevant (rough) measurements given in cm:
![Docking](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Structure-Docking.png)