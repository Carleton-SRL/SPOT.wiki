For the purposes of troubleshooting, it may be desirable to connect to one of the platform computers remotely. This can be done to debug problems on the platforms without needing to connect the boards to an external display, mouse, and keyboard.

To connect remotely, ensure that the platform and ground station PC are turned on, then:

* From the ground station PC, open the Remote Desktop Connection application:

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/rdc_1.png)

* Once the application is open, enter the IP address for the platform you want to connect with; recall, the RED platform's IP address is 192.168.0.100 and the BLACK platforms IP address is 192.168.0.101:

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/rdc_2.png)

* This will bring you to the login screen for the raspberry pi unit. The login information for both platforms is:

**Username**: pi

**Password**: raspberry

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/rdc_3.png)

* After about a minute, the raspberry pi's desktop should load, at which point you can navigate the pi as if you were directly connected through an HDMI cable. 

![](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/rdc_4.png)

* From the file browser, you can navigate to ExperimentSoftware to see data files or experiment executables which have been compiled to the platform. This folder can be a good starting point when troubleshooting.

To disconnect the platform, simply close the Remote Desktop Connection application. You can also run compiled programs directly from the terminal in linux using sudo ./[program_name].elf, where [program_name] would be the name of the compiled program (removing the square brackets, of course).

