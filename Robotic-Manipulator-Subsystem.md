## Robotic Manipulator Electrical Connections

The robotic manipulator is connected to the platform using the RS485 standard. There are two required parts for the electrical connections of the manipulator:

* [Robotis USB2DYNAMIXEL](https://emanual.robotis.com/docs/en/parts/interface/usb2dynamixel/)
* [Robotis SMPS2DYNAMIXEL](https://www.robotis.us/smps2dynamixel/)

You'll also need RS485 passthrough cables, like [these](https://www.robotis.us/robot-cable-4p-180mm-10pcs/). Lastly, the arm needs 12V to be powered. The platforms all support passing 12V. The SMPS2DYNAMIXEL uses a 5.5x2.5 mm barrel jack port. The final assembled board is shown below:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/d26bdd47-2bcb-473b-bc28-d502bb67e7d4)

The other end of the USB cable is connected directly to the platform computer - any USB port will do. The RS485 connector coming out of the SMPS2DYNAMIXEL goes to the shoulder actuator for the robotic manipulator.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/14cf3d9e-9887-4806-ae9a-56e1cb434dc5)

## Installation of the Robotic Manipulator

A video guide for this wiki is available here: https://youtu.be/ZjW5lB-b85M

To install the robotic manipulator, you need to collect the required tools. The robotic manipulator is located in the same cabinet as the compressed air tanks, and the socket screws are located in the tools drawer. There should be four socket screws which are used to install the arm:

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/ArmInstall_Screw.png)

The arm will also require something to support it during installation. If you are performing the installation alone, there is a cylindrical container in the same cabinet as the arm that is the perfect height; otherwise, work with your experiment partner to install the arm.

1. Align the male connector on the arm-side with the female connector on the face of the platform, and push until the arm is well seated.

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/ArmInstall_Seated.png)

2. Using the four socket screws, fasten the arm to the platform.

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/ArmInstall_InsertScrew.png)

3. Once all screws have been inserted, the arm should be secure. To safely transport the arm, fold it around the platform as shown:

![Compressor Diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/ArmInstall_Transport.png)

4. In order to collect data from the arm, you may use the internal encoders or the LEDs installed. To use the LEDs, simply plug in the arm LED connectors. As of writing this, the LED connectors are unlabeled, so there may be some trial and error involved.

For additional information about using the arm software, refer to the [arm-specific software section](https://github.com/Carleton-SRCL/SPOT/wiki/Arm-Specific-Software). To remove the arm, follow the instructions in reverse, or refer to this video demonstration: https://youtu.be/DBf80lnoqBc