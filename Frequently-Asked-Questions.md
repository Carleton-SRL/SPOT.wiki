**When I click "Start Experiment", nothing happens...**

_Check the power cable for the PhaseSpace system. The cable is very loose. You may have to restart the PhaseSpace computer several times to get the system to work again._

**The software GUI seems to be scaling things wrong!**

_* Can happen randomly. Try restarting MATLAB, that usually fixes the issue._

**I'm having problems with the Raspberry Pi, what can I do?**

_* Your best bet is to try connecting to the Pi remotely. If you can achieve a connection, then the Pi is still working and the problem lies elsewhere. Check that all the pre-compiled functions are still on the Pi (such as "Float.elf"). If that all checks out, there may be a hardware problem._

**I compiled my experiment and it worked just fine the first time. However, I made some changes and recompiled, and it seems that the changes are not present?**

_* This is a MATLAB bug (see [issue #3](https://github.com/Carleton-SRCL/SPOT/issues/3), which is now closed), but the most recent version of the main repository should have fixed this problem. As a workaround, you can try and manually copy the .elf file created in your experiment folder on the ground station PC to the following directory on the Raspberry Pi: /home/pi/ExperimentSoftware/MATLAB_ws/R2020a/. You should be able to run the file using the runModel function._

**I grabbed the latest code from the GitHub but it's not working correctly. What do I do?**

_* Your best bet is to raise the issue in GitHub itself, as it will notify me and I will address the problem. When opening an issue, please include details on  the steps required to replicate the problem. Note: Due to the ongoing COVID-19 pandemic, code validation is challenging so do not expect a fast turnaround. In the interim, please revert back to a previous software version._

**I have a suggestion for the software!**

_* Great! I am always looking to add new features. Please contact me through GitHub by adding your idea to the "Issues" tab and tagging it with either "Software Enhancement" or "Hardware Enhancement"._

**When I try to float a platform/run thruster check, nothing happens. What did I do wrong?**

_* When starting from a new PC, sometimes the default programs must be reinstalled. Please follow the setup procedure for [deploying basic SPOT functions](https://github.com/Carleton-SRCL/SPOT/wiki/Deploying-Basic-SPOT-Functions)._