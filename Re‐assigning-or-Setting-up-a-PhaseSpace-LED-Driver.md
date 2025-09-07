### Purpose

Should an LED battery pack for the PhaseSpace system fail for any reason and need to be replaced, it will need to be assigned an ID in order to work seamlessly with the existing software. This guide will walk users through this process.

### PhaseSpace Configuration Manager

The PhaseSpace Configuration Manager is a web-based interface for configuring the PhaseSpace system. It can be accessed by navigating to: http://192.168.1.109/. If a login prompt appears, the username is **admin** and the password is **phasespace**.

On the landing page, you should see something like this:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/5ddb9e5d-0df4-4872-8be0-34f3cc6b2fa5)

To modify the LED pack identifier, click on **LED Devices**; you should be brough to this page:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/9b561b0b-abb7-4733-b6bc-bc27e008b8f6)

On this page you should see a list of known devices:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/282ba905-6f07-4150-ab4e-873a88e6fc06)

If you are are setting up a **new** driver, you must first power on the driver by holding the white button. Once it is on, press and hold the white button until the orange light begins to blink. After 3 blinks, release the white button immediately and the driver should be encoded and should now appear on the list of available LED packs.

To assign an existing profile to an LED pack, select the LED driver you want to modify and then select the dropdown as shown below:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/cd0851f0-3540-453b-aa17-98a8ca383ca8)

The list of options by default is RED, BLUE, and BLACK:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/cfa561b0-0443-4fe3-8c5e-9e56cf59b47b)

So, as an example, to re-assign BLUE to be RED (so that the LED ID's align with the software), simply select the current BLUE driver, then use the dropdown menu to select RED. It should look like this:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/56f8cefc-13d8-4914-9a40-e5bd25e4b5ea)

You may need to force encode. This is done by clicking the force encode button (it is located between the "connect" button and the ID dropdown menu). To ensure the assignment is correct, select the **Web Clients** tab:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/d61eed1c-ab4e-446d-950a-15a7a808f8a8)

Then, select 2D/3D Viewer:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/8f6f03b0-083f-416f-a89c-9b40f386c90e)

This will bring you to the LED live viewer. On the top right, ensure that **all120** is selected as the profile. Then, to connect simply click **Connect** on the top left:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/10f655c5-800e-4152-9032-3b331ac3aecf)

Once connection has been etablished, the **Connect** button should go GREEN, and the cameras should all turn on. You should see something like this in the live display:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/ceafcf00-8b39-4f7b-8a19-52dc87573251)

Now, simply find the LEDs in the display and confirm that the ID's are correct. In this case, the previous DRONE driver should now have the RED ID's, which are 1, 3, 5, and 7, as shown:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/cffabfbe-f686-4a96-8c8a-adecd29b2840)

To close the connection, click on **Connect** a second time. NOTE: It may take some time for the driver - especially a new driver - to properly encode and for LEDs to turn on. If it is giving you trouble, hold the white button until the driver turns off, then turn it on. If the light is solid and the LEDs are not turning on, press the white button once. The orange light on the driver should start flashing. Repeat these steps until the LEDs turn on.


**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**


