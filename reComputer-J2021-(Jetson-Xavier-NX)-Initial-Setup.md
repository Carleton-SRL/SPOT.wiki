# Introduction

The reComputer J2021 is a Jetson Xavier NX-based development board designed by Seeed Studio. It boasts a six-core NVIDIA Carmel ARM® CPU, a 384-core NVIDIA Volta™ GPU, and 8GB of LPDDR4x memory. This guide will help you set up your reComputer J2021 for the first time.

# Prerequisites

* NVIDIA Jetson NX Development Board (reComputer J2021)
* Power Supply (12V-19V DC)
* Monitor with HDMI input
* HDMI Cable
* USB Keyboard
* USB Mouse
* Internet connection (Ethernet or Wi-Fi)

# Hardware Setup
* Connect the power supply to the reComputer J2021 and plug it into a power outlet.
* Connect the HDMI cable to the reComputer J2021 and monitor.
* Connect the USB keyboard and mouse.
* If using Ethernet, connect the Ethernet cable to the reComputer J2021.

# Initial Boot
* Turn on the reComputer J2021 by pressing the power button.
* Follow the on-screen prompts to complete the initial setup, including selecting language, time zone, keyboard layout, and connecting to a Wi-Fi network if necessary.

# Update System

* Once the initial setup is complete and you are at the desktop, open a terminal.
* Enter the following command to update the system to the latest packages:

`sudo apt-get update && sudo apt-get upgrade`

# Install Additional Software (Optional)

At this point, your reComputer J2021 is ready for use. You may want to install additional software or development tools depending on your project needs.
