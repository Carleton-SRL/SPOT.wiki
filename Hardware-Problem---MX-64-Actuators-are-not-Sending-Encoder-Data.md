Here are the most likely culprits:

* The communication protocol on the dynamical USB2Dynamixel is set to the wrong protocol. It should be set to RS-485:

<img width="556" alt="Screenshot 2023-03-04 at 2 13 24 PM" src="https://user-images.githubusercontent.com/68435427/222924544-2db8ff83-8794-4013-bd83-4db9a1164f00.png">

* It is a new actuator and you have not set up the ID, the baud rate is not set correctly, the firmware is out or date, the firmware is corrupted, or you are using the wrong dynamical protocol (1.0 vs. 2.0), in which case follow this [guide](https://github.com/Carleton-SRCL/SPOT/wiki/Troubleshooting-Robotis-MX-64-Actuator).

* 
