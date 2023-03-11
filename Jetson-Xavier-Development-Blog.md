## Purpose
The purpose of this post is to temporarily create a home for everything I am learning as I setup the new lab computers. This will all be properly documented later.

## Initial Setup
Nothing too fancy required. I turned on the Xavier and it brought me through a guided setup. I called the computer 'spot-red' and I'll name the rest of the computers according to that nomenclature.

Plugging in the TP-LINK TL-WN722N wireless dongle worked right out of the gate, as expected from several online posts. No configuration was required.

## Enabling SSH

One of the first things I tried was to remote connect to the computer, but I was having no luck. I followed these steps to install SSH onto the computer:

* Connect the Jetson device to a monitor and keyboard.

* Open a terminal window on the Jetson device.

* Type the following command to install the OpenSSH server:

`sudo apt-get install openssh-server`

* Once the installation is complete, start the SSH service with the following command:

`sudo service ssh start`

* In an attempt to get SSH to start on boot, I tried the following code:

`sudo systemctl enable ssh`

* Finally, to find the IP address of the Jetson device I ran the following code:

`ifconfig`

I copied the IP address associated with the Jetson device, which will be listed under the eth0 or wlan0 section. From the ground station, open a terminal window and use the ssh command to connect to the Jetson device, using the IP address Ifound in the previous step:

`ssh username@jetson_ip_address`

Replace username with the username you created on the Jetson device, and jetson_ip_address with the IP address you found in step 6. This connected me the the computer via terminal but didn't allow me to connect via remote desktop or VNC.