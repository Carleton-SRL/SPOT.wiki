# Experimental Test Bed

The facility at Carleton University has the following main components: a large gravity offset table and three spacecraft simulator platforms (chaser, target, and obstacle). The platforms utilize compressed air and air bearings to create a near-frictionless environment. These platforms are self-contained and completely autonomous during any experiments. An off-board computer is used to upload the guidance, navigation, and control (GNC) software, initiate experiments, transmit data from the motion capture cameras to the platforms, and download the experimental data at the end of each test.

<img width="1458" alt="image" src="https://github.com/user-attachments/assets/9e6f6c57-5928-47e4-83b9-7f91d6f020b2" />

## High-Level Overview

The platforms each have an NVIDIA Jetson Xavier NX Development board from [Seeed Studio](https://www.seeedstudio.com/reComputer-J2021-p-5438.html). The board features a six-core NVIDIA Carmel ARM v8.2 64-bit CPU, a 384-core NVIDIA Volta GPU with 48 Tensor Cores, and 8GB of 128-bit LPDDR4x RAM, enabling it to deliver up to 21 tera operations per second (TOPS) of compute performance. It also supports a range of standard interfaces for connecting peripherals, including Ethernet, USB, HDMI, and more. 

The GNC software is first designed in MATLAB-Simulink, where simulations can be performed prior to running an experiment. Following the simulations, the Simulink diagram is exported to an executable on-board the Xavier boards. Once the main diagram has been designed, the experiment can be initiated via GUI. Any instrumentation on the platform is integrated into the GNC software using custom Simulink driver blocks.

**MATLAB® Simulink Specifications**

| Property | Value |
| :--- | :---: |
| Diagram base rate | Min. 20 Hz–Max. 960 Hz |

The platforms are capable of performing a multitude of different experiments such as formation flying manoeuvres, stabilization of non-cooperative targets, robotic manipulation tasks, and vision-based tracking. Several experiments have already been performed using the experimental testbed, including an experimental validation for tethered capture of a spinning space debris, iterative learning control of spacecraft proximity operations based on confidence level, and the optimal deployment of a robotic manipulator. 

<img width="1138" alt="image" src="https://github.com/user-attachments/assets/f897d19c-2458-4e2b-8e5f-515c4eb43730">

## Floating Surface

A 3.5 m × 2.4 m granite table serves as the base upon which the chaser and target spacecraft float. The use of air bearings reduces the friction to a negligible level. Due to surface slope angles of 0.0026 and 0.0031 degrees along both the x and y directions, residual gravitational accelerations of 0.439 and 0.252 mm/s² perturb the dynamics of the floating platforms along the x and y directions respectively. These values were obtained by observing the free motion of the platforms and will change over time. Recalibration of the system is key to maintaining high levels of performance.

## Spacecraft Simulator Platforms

All three platforms are 0.3 m × 0.3 m × 0.3 m in terms of their height, width, and depth. The platforms consist of three easily-removable levels as shown below. The battery and required electronics, the inertial measurement unit (IMU), and the on-board computer are housed on the center level. All propulsion-related hardware, including the high-pressure compressed air tank, is located on the bottom and sub-levels. The chaser platform contains the vision system on its top level. The target and chaser platforms additionally support docking hardware, including a robotic manipulator and a docking interface. A set of solar panels can be placed on any of the platforms. A sun simulator may be used to generate high contrast lighting conditions from a single source.

<img width="800" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/e33b2052-7483-4bbe-8a81-474fecc7cd18">

The propulsion system is responsible for the translation and attitude control of the platforms. Air is delivered to the eight thrusters located below the lower deck and is passed through nozzles to produce thrust. Air pressure through the nozzles is 80 psig, which allows the thruster to produce a peak thrust of 1 N. However, the actual thrust from each thruster is greatly diminished by the pressure loss through the piping, resulting in a thrust closer to 0.25 N (or less). 

The opening and closing of the thrusters is controlled by normally-closed solenoid valves. Valves are opened in less then 10 ms through the application of 12 VDC. Each solenoid is driven by power MOSFETs, which are controlled using the on-board computer. Through intelligent on-off cycling of valves, it is possible to achieve any force or torque, within the feasible limits of the actuators. Conversion of a commanded force or torque into an on-off command sequence is accomplished through a control mixer.

**Platform Propulsion and Air Bearings Specifications**

| Property | Chaser (red) | Target (black) | Obstacle (blue) |
| :--- | :---: | :---: | :---: |
| Propellant | Air | Air | Air |
| Number of thrusters | 8 | 8 | 8 |
| Maximum thrust (single axis) | 0.25 N | 0.25 N | 0.25 N |
| Thruster operating pressure | 80 psig | 80 psig | 80 psig |
| Number of air bearings | 3 | 3 | 3 |
| Air bearing operating pressure | 60 psig | 60 psig | 60 psig |
| Actuators | Solenoid valves | Solenoid valves | Solenoid valves |

### Mass Properties

**Platform Geometry and Mass Properties**  
*[C = docking cone; DP = docking port]*

| Property | Chaser (red) | Target (black) | Obstacle (blue) |
| :--- | :---: | :---: | :---: |
| Length, width, and height | 0.3 m × 0.3 m × 0.3 m | 0.3 m × 0.3 m × 0.3 m | 0.3 m × 0.3 m × 0.3 m |
| Mass<sup>a</sup> | 13.750 kg | 13.220 kg | 12.770 kg |
| Inertia<sup>a</sup> | 0.235 kg &middot; m² | 0.243 kg &middot; m² | 0.222 kg &middot; m² |
| Center of mass<sup>a</sup> (*x*, *y*) | (0.0146 m, −0.0154 m) | (0.0103 m, −0.0103 m) | (0.0113 m, −0.0173 m) |
| Accessory add-ons | C | DP | None |

<sup>a</sup>Platform mass properties include a fully pressurized 1.352 kg air tank. The chaser includes the docking cone, the target includes the docking port, and the obstacle has no docking hardware attached.

## PhaseSpace X2E Motion Tracking System

To determine the ground-truth position of the platforms during an experiment, an array of ten PhaseSpace motion capture cameras track the inertial position of light emitting diodes (LEDs), each with their own unique pulse frequency. The reported resolution of this camera system is 0.01 mm, and position measurements are made in x, y, and z directions. Both platforms have 4 LEDs, with one located at each corner of the platform’s top panel. Using these, the PhaseSpace software can derive the quaternions of the rigid body to provide a measurement of the attitude, as well as track the center of gravity positions of the spacecraft in inertial space. 

<img width="768" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/57c93e80-eb3d-44b9-80ea-669cc70bcb00">

**PhaseSpace Impulse X2E Motion Capture Specifications**

| Property | Value |
| :--- | :---: |
| Number of cameras | 10 |
| Capture rate | Max. 960 frames/s |
| Tracking precision | 0.01 mm |

## Robotic Manipulator & Gripper

The robotic manipulator consists of a modified version of the pro-series robotic arms available from CrustCrawler. Some modifications to the arm were required to ensure compatibility with the spacecraft, as well as to improve the overall rigidity of the linkages. The completed manipulator consists of two linkages, followed by the electromagnetic gripper. The gripper component is attached to the distal link of the robotic manipulator. Once the gripper is inserted into the dock, the electromagnet on the target spacecraft is turned on, which ensures a rigid capture. Each joint is actuated using a Dynamixel MX-64, which are "smart" actuators. In this case, a smart actuator refers to the fact that each joint actuator has a built-in PID controller and corresponding sensors, in addition to the motor itself.

<img width="800" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/3696c41f-36ad-43ef-8afe-075f298cea59">

<!-- <img width="800" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/eb71d1e9-4eac-4d09-ab2c-6ccbeff01ad8"> -->

**Dynamixel MX-64 Specifications**

| Property | Value |
| :--- | :---: |
| Stall torque (12 V) | 6 Nm |
| No-load speed | 63 rpm |
| Weight | 126 g |
| Resolution | 0.088° |

## Vision Sensor Suite

The vision sensor suite is located on the top level of the chaser platform. A ZED 2 stereo camera connected to the onboard vision computer—an NVIDIA Jetson TX2 or Orin development board—via USB is used alongside vision-based algorithms. The camera is equipped with a wide-angle 8-element all-glass dual lens with optically correct distortion. The field of view is 110°(H) × 70°(V) × 120°(D). Videos can be recorded at a maximum resolution of 2208 × 1242 pixels per lens at a rate of 15 frames-per-second (FPS).

An ICI 9320P thermal camera provides infrared imaging capabilities to detect temperature variations and thermal signatures. This thermal camera enhances the platform’s ability to operate in low-visibility conditions and aids in target identification and tracking.

A Garmin LIDAR-Lite v3 Laser Rangefinder is also installed on the chaser platform. This sensor is a high-performance, compact LIDAR (Light Detection and Ranging) that provides precise distance measurements. It operates with a range of up to 40 m and a resolution of 1 cm, and can thus provide reliable distance data for real-time path planning and collision avoidance.

The Intel LiDAR camera L515 is also installed on the chaser platform. This LiDAR provides depth measurements over an operating range of 9 m to 0.25 m with reported depth errors ranging from <14 cm to <5 cm, depending on the distance. The LiDAR is also equipped with an RGB camera and IMU.

Finally, the vision suite also includes a [DVXplorer Micro](https://docs.inivation.com/hardware/current-products/dvxplorer-micro.html). This is a neuromorphic camera from [Inivation](https://inivation.com/) and is the most recent vision sensor addition. Neuromorphic cameras asynchronously measure changes in logarithmic brightness at the pixel level. Data from these sensors is referred to as "event" data. Each event data packet contains the event pixel coordinates, a timestamp in microseconds, and a polarity value which indicates the sign of the change in brightness. This sensor offers interesting advantages over traditional optical cameras, namely: (1) low latency; (2) high dynamic range--up to 120 dB; and (3) sparse data packets and low power consumption. An excellent survey paper on these sensors is available [here](https://arxiv.org/abs/2408.13627).

<img width="1403" alt="diagram-20250903" src="https://github.com/user-attachments/assets/e3671900-7b49-4c0c-bd90-831336f9181c" />

**Vision System (ZED 2) Specifications**  
*Source: [Stereolabs ZED 2i Datasheet via RobotShop](https://cdn.robotshop.com/rbm/6fadc11e-f9e0-4be9-a52a-4c691a295179/0/035f8ba4-4c7c-4d52-92c8-e62703aedb45/4202a3ed_zed-2i-datasheet.pdf)*

| Property | Value |
| :--- | :---: |
| Output resolution | Max. 2 × (2208 × 1242) @ 15 frames/s |
| Field of view | Max. 110°(H) × 70°(V) × 120°(D) |
| Depth range | 0.3 to 20 m |
| Depth accuracy | &lt;5% up to 15 m |
| Weight | 166 g |

**ICI 9320P Thermal Camera Specifications**  
*Source: [ICI 9320 P-Series IR Camera Datasheet](https://f.hubspotusercontent10.net/hubfs/20335613/ici-9320-p-series-ir-camera-data-specifications.pdf)*

| Property | Value |
| :--- | :---: |
| Pixel Resolution | 320 × 240 |
| Spectral Band | 7 µm to 14 µm |
| Thermal Sensitivity (NETD) | < 0.02 °C at 30 °C (20 mK) |
| Frame Rate | 60 Hz |
| Dynamic Range | 14-bit |
| Weight | 47 g (without lens) |

**Garmin LIDAR-Lite v3 Laser Rangefinder Specifications**  
*Source: [Garmin LIDAR-Lite v3 Specifications](https://ca.robotshop.com/products/lidar-lite-3-laser-rangefinder)*

| Property | Value |
| :--- | :---: |
| Range | 0 to 40 m |
| Accuracy | ± 2.5 cm |
| Rep Rate | 1 to 500 Hz |
| Operating Voltage | 4.75 - 5 VDC |
| Interface | I2C or PWM |
| Weight | 34 g |

**Intel RealSense L515 LiDAR Depth Camera Specifications**  
*Source: [Intel RealSense L515 Datasheet](https://robotskull.net/products/intel-realsense-lidar-depth-camera-l515)*

| Property | Value |
| :--- | :---: |
| Depth Stream Output Resolution | 1024 × 768 @ 30 fps |
| RGB Sensor Resolution | 1920 × 1080 @ 30 fps |
| Depth Range | 0.25 m to 9 m |
| Depth Field of View | 70° × 55° (±2°) |
| Minimum Depth Distance (Min-Z) | 0.25 m |
| Weight | 100 g |

**iniVation DVXplorer Micro Specifications**  
*Source: [iniVation DVXplorer Micro Datasheet](https://docs.inivation.com/_static/hardware_guides/dvxplorer-micro.pdf)*

| Property | Value |
| :--- | :---: |
| Spatial Resolution | 640 × 480 |
| Temporal Resolution | 200 µs |
| Typical Latency | < 1 ms |
| Dynamic Range | ~ 90 dB to ~ 110 dB |
| Max Throughput | 450 MEPS |
| Weight | 16 g (without lens) |
---
**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**