# Overview
The lab utilizes two different Jetson boards as of 2024: the Jetson Xavier NX (for guidance and control) and the Jetson Orin (for computer vision tasks). It is sometimes necessary to flash one or more of the Jetson computers so as to have a clean installation. This can resolve any number of problems, include accidental installation of conflicting software or the accidental deletion of critical OS files. Other then damage to the hardware itself, there is very little that flashing the computers can't repair. To flash the computers, you will need the following:

- 1x Female-to-Female Jumper Cable;
- 1x Ethernet Cable;
- 1x 12V/5A Power Supply;
- 1x Spare Computer w/ Ubuntu 22.04 LTS (for the Orin) or Ubuntu 18.04 LTS (for the Xavier);

> [!WARNING]
> **While you can get quite far into the process using Windows Subsystem for Linux, the flashing WILL eventually fail. The process of flashing the Jetson REQUIRES a dedicated Linux computer with USB ports. Note, using Ubuntu 18.04 is possible but you will only be able to install JetPack 5.1.4 on the Jetson Orin. Furthermore, the Xavier boards are required to have JetPack 4.6.6 to ensure proper GPIO pin control. This means it is often simpler to have a primary Linux computer you are comfortable using and relying instead on Docker.** 

> [!WARNING]
> **Only use power supplies provided by NVIDIA, as using other boards may cause electrical damage.** 

# First Steps
The following steps can be used to flash either board:

1. Using the female-to-female jumper cable, short the **GND** and **FC REC** pins, as shown:

![image](https://github.com/user-attachments/assets/c4512c81-0843-43a9-9350-16e5a69fa62e)

2. (Optional) Connect the ethernet cable from your Jetson to your router.

3. Connect the board to the Linux computer via USB (note that the Orin has a USB-C port while some of the older Xavier boards use a USB Micro B port).

4. Connect the 12V/5A power supply to the Jetson.

5. If you have not already done so, create an [NVIDIA Developer Account](https://developer.nvidia.com/login).

6. On your Linux computer, open the terminal and confirm that the boards are connected and have booted into recovery mode. Type `lsusb` into the terminal. For the Jetson Xavier NX, you should see `ID 0955:7e19 NVIDIA Corp. APX`. For the Jetson Orin, you should see `ID 0955:7323 NVIDIA Corp. APX`. 

> [!IMPORTANT]
> **The ID for all Xavier computers will be the same, and the ID for all Orin boards will also be the same. These IDs indicate the computers are in recovery mode. If the IDs are different them those listed above, then the computers are NOT in recovery mode**. 

# Flashing from an Ubuntu Desktop

7. Next, download the NVIDIA SDK manager from [this link](https://developer.nvidia.com/sdk-manager). Note, you will need to have an NVIDIA developer account to download this file.

8. Place the **sdkmanager.deb** file somewhere accessible, such as the home folder. Then, install the manager from the terminal using the command `sudo apt install ./sdkmanager_2.2.0-12021_amd64.deb`.

9. Once the sdkmanager is installed, run it from the terminal by typing `sdkmanager`. This will open the following window:

![image](https://github.com/user-attachments/assets/a4041ecd-bbd3-4ec3-81cd-fc5dde7c3e84)

> [!IMPORTANT]
> **You will need to log into your NVIDIA developer account here. In the image above, I have already logged into my account**. 

10. Once logged into your account, you should see the window below:

![image](https://github.com/user-attachments/assets/766bedab-283d-4463-bf66-c152eb17bc81)

> [!IMPORTANT]
> **When flashing the Jetson Xavier NX computer, you may see the prompt below. Ensure you select the first option**. 

![image](https://github.com/user-attachments/assets/0530b7cf-a30c-4bb0-90fe-7bc9bf4dbd66)

11. Under Product Category, ensure that Jetson is selected.

12. Under System Configuration, I recommend unchecking Host Machine. The Target Hardware should automatically pick up the correct hardware, which in this case is the Jetson Orin NX 16GB.

13. Under SDK Version, select the JetPack SDK you want to install. Generally, the latest compatible version should be installed, unless you have old code that will not work with the latest SDK.

14. Under Additional SDKs, you will find extra options to install. Generally, for a clean installation we can leave these unselected. These can always be installed later if desired. The final options should look something like this:

![image](https://github.com/user-attachments/assets/e5476646-bd79-4a1d-aab7-1bc8a07f1b9e)

> [!IMPORTANT]
> **In the sample image, I am indeed using Ubuntu 22.04. As previously mentioned, I recommend using Ubuntu 20.04**. 

15. Click on Continue to Step 02 to proceed. This should bring you to this page:

![image](https://github.com/user-attachments/assets/cceb500c-1c88-487b-a3be-0617e7e13730)

16. Select the specific files you want installed. The bare minimum installation is everything under `Jetson Linux` (assuming you goal is to flash the computer). Alternatively, you can also use this tool to install runtime components or specific SDK components WITHOUT flashing the computer. For most cases, you can leave the defaults selected.

> [!IMPORTANT]
> **The Jetson Xavier NX computers have 16 GB of eMMC memory while the Jetson Orin NX 16GB has a 128 GB SSD drive. Thus, if you choose to install all possible components onto the Xavier computer, you will find that it consumes most of the space on the Xavier boards. Unless you have specific code that needs to leverage CUDA, I recommend only selecting `Jetson Linus Image` and `Flash Jetson Linux` for the Xavier**. 

17. Accept the terms and conditions of the license agreement and click on Continue to Step 03, and you will be prompted to enter your password for the Ubuntu 20.04 host machine:

![image](https://github.com/user-attachments/assets/dd5f61e1-0fde-43d8-b21d-886644501763)

18. At some point during the flashing, you will be asked to enter information for the board. The image below shows this prompt for the Jetson Xavier NX flashing:

![image](https://github.com/user-attachments/assets/e2c87c38-ad4e-4002-820a-2600d8465531)

19. Leave the OEM Configuration as `Pre-Config`, and set the username and password for the Jetson according to which computer it is:

* Chaser - username: spot-red - password: srcl2023
* Target - username: spot-black - password: srcl2023
* Obstacle - username: spot-blue - password: srcl2023
* Vision - username: spot-vision - password: srcl2023

20. Allow the process to complete, which can take upwards of an hour depending on which components are being installed and the speed of the host machine.

# Flashing from the Command Line (via Docker)

This method is highly recommended for users on **Fedora**, Arch, or newer Ubuntu versions where installing the specific dependencies for the SDK Manager native app is difficult. It isolates the build environment while using the host's USB hardware to communicate with the Jetson.

7. **Prerequisites (Host Machine Configuration)**
   Before starting, you must ensure your host machine supports ARM emulation (required for building the Jetson file system) and has the Docker engine installed.

   *   **For Fedora Users:** You must install `qemu-user-static` and register it with the kernel. Without this, the flashing process will fail with an `Exec format error` when trying to install packages into the Jetson's root file system.
       ```bash
       sudo dnf install qemu-user-static
       sudo systemctl restart systemd-binfmt
       ```
   *   **Verify Emulation:** Run `cat /proc/sys/fs/binfmt_misc/qemu-aarch64` and ensure the status is `enabled` and flags include `F`.

8. **Load and Prepare the Docker Image**
   Locate your downloaded SDK Manager Docker image (e.g., `sdkmanager-[version]_docker.tar.gz`) and load it. We recommend tagging it as `latest` to simplify the run commands.

   ```bash
   # Load the image
   sudo docker load -i sdkmanager-2.4.0.13235-Ubuntu_18.04_docker.tar.gz
   
   # Check the loaded image name/tag
   sudo docker images
   
   # Tag it for ease of use (replace [EXISTING_TAG] with the tag from the command above)
   sudo docker tag sdkmanager:[EXISTING_TAG] sdkmanager:latest



You have now successfully flashed your Jetson computer!

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**


