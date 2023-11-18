### Linux to Windows

On the ground station computer, open a command prompt window:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/887dec74-7e52-49fc-bf8a-f3d9bb7d6c34)

Then, navigate to the PuTTY directory using `cd C:\Program Files\PuTTY`.

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/8b7c0cc4-096c-428f-9c2c-a130e4e5e409)

Once there, simply use the following format to get whatever file you want off of the Linux computer remotely. Here is a sample:

`pscp.exe -pw srcl2023 -r spot-red@192.168.1.110:/home/spot-red/pwm_script.py C:\Users\SPOT\Documents\`

This line will copy the file `pwm_script.py` from the spot-red platform to the ground station computer, and will place it in the documents folder.

### Windows to Linux
To copy a file or folder from the Windows-based ground station to the remote Linux machines, in the same command prompt use the following code:

`pscp.exe -pw srcl2023 -r C:\Users\SPOT\Documents\pwm_script.py spot-red@192.168.1.110:/home/spot-red/`

This line will copy the file `pwm_script.py` from the ground station to the spot-red Xavier, and will place it in the /spot-red/ folder.