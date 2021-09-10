# Experimental Test Bed

The facility at Carleton University has three main components: a large gravity offset table and two spacecraft simulator platforms (chaser and target). The platforms utilize compressed air and air bearings to create a near-frictionless environment. These platforms are self-contained and completely autonomous during any experiments. An off-board computer is used to upload the guidance, navigation, and control (GN&C) software, initiate experiments, and download the experimental data at the end of each test.

![SPOT platforms, robotic manipulator, and gravity offset table](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Labv2_bw-1.png)

## High-Level Overview

The platforms utilize a Raspberry Pi 3 (RP3) running a Raspbian Buster Linux distribution, allowing for the execution of control commands and the logging of data while also providing an interface for the various instruments on-board. The GN&C software is first designed in MATLAB-Simulink, where simulations can be performed prior to running an experiment. Following the simulations, the Simulink diagram is exported to an executable on-board the RP3. Once the main diagram has been designed, the experiment can be initiated via GUI. Any instrumentation on the platform is integrated into the GN&C software using custom Simulink driver blocks.

![Overview of laboratory hardware](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/LabHardwareOverview-1.png)

The platforms are capable of performing a multitude of different experiments such as formation flying manoeuvres, stabilization of non-cooperative targets, robotic manipulation tasks, and vision-based tracking. Several experiments have already been performed using the experimental testbed, including an experimental validation for tethered capture of a spinning space debris, iterative learning control of spacecraft proximity operations based on confidence level, and the optimal deployment of a robotic manipulator. A summary of the relevant specifications is shown below. 

![SPOT platforms, robotic manipulator, and gravity offset table](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/PlatformSpecs.png)

## Floating Surface

A 3.5 m by 2.4 m granite table serves as the base upon which the chaser and target spacecraft float. The use of air bearings reduces the friction to a negligible level. Due to surface slope angles of 0.0026 and 0.0031 degrees along both the x and y directions, residual gravitational accelerations of 0.439 and 0.252 mm.s-2 perturb the dynamics of the floating platforms along the x and y directions respectively. These values were obtained by observing the free motion of the platforms and will change over time. Recalibration of the system is key to maintaining high levels of performance.

## Chaser \& Target Spacecraft

Both platforms are 0.3 by 0.3 by 0.3 m in terms of their height, width, and depth. The platforms consist of three easily-removable levels as shown below. The chaser platform contains the vision system on the top level, while the battery and required electronics, the IMU, the on-board computer, and the reaction wheel are housed on the center level. All propulsion-related hardware, including the high-pressure compressed air tank, is located on the bottom and sub-levels. The target spacecraft is identical to the chaser, but does not include a reaction wheel or a vision system.

![Chaser subsystems](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Subsystems-1.png)

The propulsion system is responsible for the translation and attitude control of the platforms. Air is delivered to the eight thrusters located below the lower deck and is passed through nozzles to produce thrust. Air pressure through the nozzles is 80 psig, which allows the thruster to produce a peak thrust of 1 N. However, the actual thrust from each thruster is greatly diminished by the pressure loss through the piping, resulting in a thrust closer to 0.25 N. 

The opening and closing of the thrusters is controlled by normally-closed solenoid valves. Valves are opened in less then 10 ms through the application of 12 VDC. Each solenoid is driven by power MOSFETs, which are controlled using the on-board computer. Through intelligent on-off cycling of valves, it is possible to achieve any force or torque, within the feasible limits of the actuators. Conversion of a commanded force or torque into an on-off command sequence is accomplished through a control mixer.

To control the attitude of the chaser spacecraft without using the thrusters, a reaction wheel is available. When the rotational speed of the reaction wheel is increase, an equal and opposite torque is imparted to the spacecraft. For a spacecraft, this provides an alternative to spending fuel using the thrusters, which can be beneficial under certain circumstances.

![Chaser reaction wheel](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/ReactionWheel.png)

This reaction wheel present on the chaser platform was specifically designed and built for SPOT. A stainless steel wheel was machined from a solid cylinder. The wheel rotates on a bearing to ensure that the weight of the wheel is transmitted through the aluminum base plate. A brush-less motor and gearbox are located underneath the center of the wheel so that they provide a torque to induce the rotation of the wheel. Thus, by changing the wheel speed as a function of time, it is possible to achieve any torque. The on-board computer sends the rotational speed to a speed controller, which controls the change in speed using closed-loop feedback control.

## PhaseSpace X2E Motion Tracking System

To determine the ground-truth position of the platforms during an experiment, an array of eight PhaseSpace motion capture cameras track the inertial position of light emitting diodes (LEDs), each with their own unique pulse frequency. The reported resolution of this camera system is 0.01 mm, and position measurements are made in x, y, and z directions. Both platforms have 4 LEDs, with one located at each corner of the platform’s top panel. Using these, the PhaseSpace software can derive the quaternions of the rigid body to provide a measurement of the attitude, as well as track the center of gravity positions of the spacecraft in inertial space. There are also 3 LEDs on the robotic manipulator, which are used to track the positions of the elbow joint, the wrist joint, and the end-effector in inertial space. 

![PhaseSpace X2E motion tracking cameras](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/Cameras-1.png)

## Robotic Manipulator \& Gripper

The robotic manipulator consists of a modified version of the pro-series robotic arms available from CrustCrawler. Some modifications to the arm were required to ensure compatibility with the spacecraft, as well as to improve the overall rigidity of the linkages. The completed manipulator consists of two linkages, followed by the electromagnetic gripper. The gripper component is attached to the distal link of the robotic manipulator. Once the gripper is inserted into the dock, the electromagnet on the target spacecraft is turned on, which ensure a rigid capture. Thus, this capture mechanism is active in the sense that it requires the chaser be functional and cooperative. The assembled robotic manipulator can be seen in Fig. 1. Each joint is actuated using a Dynamixel MX-64, which are "smart" actuators. In this case, a smart actuator refers to the fact that each joint actuator has a built-in PID controller and corresponding sensors, in addition to the motor itself.

![PhaseSpace X2E motion tracking cameras](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/LINKAGE_2-1.png)