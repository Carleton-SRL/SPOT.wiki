#WIP
This guide is a WIP for setting up the hardware PWM.

## The Hardware

* You need to buy: https://ca.robotshop.com/products/mini-maestro-12-channel-usb-servo-controller-assembled
* The latest Windows drivers are: https://www.pololu.com/docs/0J40/3.a
* The latest firmware is: https://www.pololu.com/docs/0J40/4.f

## Photo Documentation

* Download driver:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/ba950ca1-6741-4b3f-8412-972971b0a869)

* Unzip the folder and run 'setup':

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/6083b74c-d657-4cdb-be10-cc9ac10f51e2)

* Accept all the default installation settings. If done correctly, you should be able to search for and open the `Maestro Control Center` on the Windows computer.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/28d7e0da-edb3-4871-9228-c7468d71c5b2)

* Plug in the Maestro to the Windows PC via USB Micro B. You should see a solid green light and a blinking yellow light.

* Open the Maestro Control Center. As long as you ONLY have one Maestro plugged in at a time, you should see the green light start to blink rapidly, and the control center should automatically locate the device.

* The firmware needs to be upgraded, so download the latest firmware (https://www.pololu.com/file/0J1169/usc03a_v1.03.pgm):

<img width="450" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/bb39ce08-3761-4dbf-af94-5400224b9e7d">

* In the control center, click on `Device`, then `Upgrade Firmware`:

<img width="611" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/e3aec034-7cfb-4538-9034-36d457035791">

* Click `Proceed` and you'll be prompted to point to the firmware file you just downloaded. Browse to the file:

<img width="841" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/e9c78dbb-a1a6-46e3-ae17-2cb437822768">

* Select the correct COM port. Usually, there is only one option. But, if in doubt, check the device manager:

<img width="579" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/1e6a5f86-e31e-4e0c-b460-190f58418264">

* In this case, it is COM8. Now, click on `Program`, then `Yes` to proceed. The device should automatically reconnect, and you should now be at Firmware Version 1.03.

* Next we next the PWM frequency. This is done on the `Channel Settings` tab of the control center:

<img width="658" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/3e5e51cd-813d-4710-b866-faca0cad0b53">

* By default, the frequency is set to 50Hz. For our thrusters, we want to set that to 5Hz. This is done by changing the `Period` in the `Advanced Pulse Control` box at the bottom of the page.

<img width="158" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/d89e9dc4-d29c-4ed7-89b3-51a7ad77560b">

* Because of how PWM works, you can set any value between 182 ms and 222 ms. We will set it (somewhat arbitrarily) to 190 ms. Once done, you should see the rate column update and it should display 5 Hz across all channels. Click `Apply Settings` to save the settings to the board.
