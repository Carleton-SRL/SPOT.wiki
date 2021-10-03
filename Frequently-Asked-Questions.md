**How do I record high quality videos of my experiments?**

_* We have four security cameras in the lab, all of which record the last 48 hours of footage. You can use the application called QC Viewer on the laboratory ground station computer to export the footage per the [instructions in the wiki](https://github.com/Carleton-SRCL/SPOT/wiki/Exporting-Experiment-Videos-with-QC-Viewer)._

**I compiled my experiment and it worked just fine the first time. However, I made some changes and recompiled, and it seems that the changes are not present?**

_* This is a MATLAB bug (see issue #2, which is now closed), but the most recent version of the main repository should have fixed this problem. As a workaround, you can try and manually copy the .elf file created in your experiment folder on the ground station PC to the following directory on the Raspberry Pi: /home/pi/ExperimentSoftware/MATLAB_ws/R2020a/. You should be able to run the file using the runModel function._

**Help! My experiment worked yesterday, but today one of the platforms is not stable and I did not change anything.**

_* This happens occasionally, I've seen many experiments where it works one day and then fails the next day. The most likely culprits are 1) the motion tracking system calibration has drifted - refer to the [calibration guide](https://github.com/TheElectricDream/SPOT/wiki/PhaseSpace-Calibration-Procedure) - and 2) there has been a change in the mass or inertia. Unless you have added signficant weight to a platform, try calibrating the motion capture system. If that fails, change the gains for the PID controller in the Run_Initializer.m script._

**I just finished an experiment, but clicking on “Save Data” does not extract any data… Furthermore, when I manually check on the Raspbbery pi, there is no saved data! What gives?**

_* The most likely culprit is that you did not properly terminate the experiment before you tried to save the data. While the experiment is running, data is temporarily saved in a buffer to save on headroom. Once the experiment has been stopped (by clicking “Stop Experiment” in the GUI, or by running the stopModel function), the data is saved to a .mat file. If you try to save the data before terminating the experiment, the data will be corrupted and you won’t be able to open it, or it will simply cease to exist._

**I just compared the experiment and simulation data, and there seems to be a significant error. What could be going on?**

_* There are a few possible causes. First, note that the experiment will not start until the LEDs have successfully connected. Once the LEDs are connected, this becomes t = 0 seconds in the experiment. Thus, if it take 5 seconds to connect, there will be a 5 second delay between simulated and experiment data. To fix this, you can post-process the data so that it is time aligned properly (either using the timeseries MATLAB function or by simply adding samples). Another culprit could be the mass properties of the platform are wrong, which would cause errors between the simulation and experiment. Check that the mass properties are correct. Lastly, check that the positions of the LEDs are correct relative to the center of mass, and check that the [PhaseSpace calibration has been done recently](https://github.com/TheElectricDream/SPOT/wiki/PhaseSpace-Calibration-Procedure)._

**I grabbed the latest code from the GitHub but it's not working correctly. What do I do?**

_* Your best bet is to raise the issue in GitHub itself, as it will notify me and I will address the problem. When opening an issue, please include details on  the steps required to replicate the problem. Note: Due to the ongoing COVID-19 pandemic, code validation is challenging so do not expect a fast turnaround. In the interim, please revert back to a previous software version._

**I have a suggestion for the software!**

_* Great! I am always looking to add new features. Please contact me through GitHub or via my Carleton email address (alexcrain@cmail.carleton.ca)._

**How can I get footage of my experiment?**

_* The laboratory is equipped with 4 security cameras, with one positioned above the table to get a good view of the experiment. Footage is saved up to 24 hours. To pull footage, you must be using the laboratory PC. Open QC Viewer (shortcut in the taskbar), and tab over to playback. You can select LabCameras on the right, and load the last 24 hours._

**When I try to float a platform/run thruster check, nothing happens. What did I do wrong?**

_* When starting from a new PC, sometimes the default programs must be reinstalled. Please follow the setup procedure for [deploying basic SPOT functions](https://github.com/Carleton-SRCL/SPOT/wiki/Deploying-Basic-SPOT-Functions)._