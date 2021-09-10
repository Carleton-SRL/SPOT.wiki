**Help! My experiment worked yesterday, but today one of the platforms is not stable and I did not change anything.**

_* This happens occasionally, I've seen many experiments where it works one day and then fails the next day. The most likely culprits are 1) the motion tracking system calibration has drifted - refer to the [calibration guide](https://github.com/TheElectricDream/SPOT/wiki/PhaseSpace-Calibration-Procedure) - and 2) there has been a change in the mass or inertia. Unless you have added signficant weight to a platform, try calibrating the motion capture system. If that fails, change the gains for the PID controller in the Run_Initializer.m script._

**I grabbed the latest code from the GitHub but it's not working correctly. What do I do?**

_* Your best bet is to raise the issue in GitHub itself, as it will notify me and I will address the problem. When opening an issue, please include details on  the steps required to replicate the problem. Note: Due to the ongoing COVID-19 pandemic, code validation is challenging so do not expect a fast turnaround. In the interim, please revert back to a previous software version._

**I have a suggestion for the software!**

_* Great! I am always looking to add new features. Please contact me through GitHub or via my Carleton email address (alexcrain@cmail.carleton.ca)._

**How can I get footage of my experiment?**

_* The laboratory is equipped with 4 security cameras, with one positioned above the table to get a good view of the experiment. Footage is saved up to 24 hours. To pull footage, you must be using the laboratory PC. Open QC Viewer (shortcut in the taskbar), and tab over to playback. You can select LabCameras on the right, and load the last 24 hours._

**When I try to float a platform/run thruster check, nothing happens. What did I do wrong?**

_* When starting from a new PC, sometimes the default programs must be reinstalled. Please follow the setup procedure for [deploying basic SPOT functions](https://github.com/Carleton-SRCL/SPOT/wiki/Deploying-Basic-SPOT-Functions)._