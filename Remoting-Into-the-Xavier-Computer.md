## Via Terminal

Remoting into the Xavier computers is best done via SSH. This can be done in two ways. The first method uses Ubuntu for Windows (UFW). To start UFW, click on the icon in the ground station computers taskbar:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/12a164a2-453c-439e-b7ff-acb2f4a4d890)

Once you have started UFW you will be greeted with the following terminal:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/a8defc28-5923-4ba9-9071-bbe331da2a54)

From this terminal, you can SSH into the other lab computers. Here are the commands for each of the computers:

`ssh spot-red@192.168.1.110`

`ssh spot-black@192.168.1.111`

`ssh spot-blue@192.168.1.112`

The password for all three platform computers is `srcl2023`.

For non-Linux users, some common commands to navigate include:

* `cd`: This command takes you to a directory. So, `cd Desktop` will bring you to the `Desktop` directory.
* `sudo`: This command is equivalent to running something as an administrator in Windows. Certain programs will not work without this command.
* `ls`: This command lists all files and folders in the current directory.
* `touch FILENAME`: This command creates a new text file in the current directory called `FILENANE`.

Once done, a gentle exit from the ssh session is to use the keyboard shortcut `CTRL + D`, which causes a `logout`.

## Via GUI

You can also access the platform computers remotely using the SPOT GUI. Under the `Direct Hardware Control` tab, you can click on any of the `Open Remote SSH Command Shell` buttons to remotely access the selected platform. Note that the buttons are disable in the image below; you need to have selected your active platforms and established a connection with them.

<img width="1475" alt="image" src="https://github.com/user-attachments/assets/718ea9fd-7ea4-4d9f-97f0-bd53947272a9" />

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**
