Assuming you have successfully completed the [initial software setup](https://github.com/Carleton-SRCL/SPOT/wiki/Initial-Software-Setup) on your Windows 10 PC, let's get set up to run a simulation. Simulations for SPOT3 are performed in MATLAB-Simulink, using [fixed step solver](https://www.mathworks.com/help/simulink/ug/fixed-step-solvers-in-simulink.html) (ODE4 to be precise). Note that simulations using [variable step solvers](https://www.mathworks.com/help/simulink/ug/compare-solvers.html) are currently not supported. 

To get started, open up an instance of MATLAB 2020a and navigate to the SPOT3 directory. It should look something like this:

![Current folder](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/CurrentFolder.png)

To create a new project, run the [Setup_Experiment.m](https://github.com/Carleton-SRCL/SPOT/blob/main/Setup_Experiment.m) script. This will open a prompt in which you can enter the name of your project (**SPACES ARE NOT ALLOWED IN THE NAME**). For this case, we will call the project "GitHubDemonstration".

![New project](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/NewProject.png)

Once "OK" has been clicked, all necessary files are copied from \SPOT3\Template_Files\\ and renamed according to the project name. Do NOT edit the Template_File or you will break the software for future users! While in your newly created project directory, open Run_Initializer.m. This script contains the basic variables you can manipulate for your simulation. Of course, feel free to add additional constants and variables when you create a complex simulation. For now, we will leave everything default. Run the script, and the SPOT GUI should open.

![New project](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/GUI.png)

From the GUI, you can also manipulate some constants, such as the platform masses and inertias. Generally, these values should be left alone, unless significant weight changes have occurred. These values are pulled from the initializer script, so for permanent changes they must be changed in the script itself, not the GUI.

The next step is to select the "Active Platforms". As of writing this entry, the only platforms supported are RED and BLACK. A third platform, BLUE, is technically supported by the software but has not been constructed. Note that the ARM option is greyed out; the arm can still be used in any experiments, but simulations are not supported at this time. Also of note are the "Aux Parameters", which contain the time and sample rate for the simulation (and experiment!). The time is the sum of the sub-times as defined in lines 105-120 of the initializer:

![New project](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/SimTimes.png)

Do not edit the time in the GUI! The rate represents the rate at which the diagram will run, it is set to 20 Hz by default, but has been tested up to 1000 Hz. The maximum allowable rate is a function of the complexity of the simulation and experiment. Generally speaking, it is best practice to keep the rate as low as possible, as this will minimize the risk of data buffering.

A secondary rate parameter is present in the initializer script, under the variable name _serverRate_. This represents the rate at which data is pulled from the PhaseSpace system. For now, this rate must always be less then the base rate due to the UDP code provided by PhaseSpace not functioning properly. If the rate is set too high, data will buffer and the experiment will lag, causing the platforms to lose control.

Select RED and BLACK as the active platforms and click on the "Confirm Options" button. The two platforms should appear in the Simulation section of the GUI at their respective drop positions (as defined in the initializer). Normally, before running a simulation you would make changes to the simulation code so it runs whatever you want to simulate. 

This is done by navigating to the top level of the Simulink diagram and then entering the Phase #3: Experiment subsystem. From there, you can select either to Change RED Behavior or Change BLACK Behavior. Inside both of these you will find the "Sub-Phases" for the simulation/experiment. Generally speaking, sub-phases 1-3 are:

* Hold the platforms at their initial positions and then turn off the pucks.
* Wait for a few seconds.
* Turn on the pucks.

Thus, when creating your own custom project it is best practice to do most of the major changes within the Sub-Phase #4 subsystem. Of course, advanced users can ignore this warning, as the template is only a guide. For this demonstration, we will not make any changes to the template code, so the RED platform should do a circular trajectory around BLACK as it tumbles at a fixed rate. 

Going back to the GUI, click on the "Run Simulation" button. It may take some time for the diagram to compile, a small window should open up indicating that the simulation is running once the diagram has compiled.

Once the simulation is complete, the "Play Animation" button will become available to the user. This allows you to play back the simulation you just ran at various speeds. The speed of the animation is controlled using the slider under "Animation Speed". The simulation data is stored in the _dataPacket_ variable in the workspace. To save the data using the GUI, click on the "Save Simulation" button. All data (simulated and experimental) is stored under the _Saved Data_ folder, with a time stamp indicating when the data was saved.

Congratulations! You have just completed your first simulation, and if you ran the animation you should have seen that RED successfully tracked a tumbling BLACK platform in a circular trajectory! Get used to that trajectory, you'll be seeing it a lot during your studies...

A small note, at this time the "Create Video" option is not functional. Look forward to that in a future update!

You are now ready to [perform an experiment](https://github.com/Carleton-SRCL/SPOT/wiki/Running-an-Experiment)! First, familiarize yourself with the [facility itself](https://github.com/Carleton-SRCL/SPOT/wiki/Overview-of-the-Spacecraft-Proximity-Operations-Testbed), the [cleaning procedure](https://github.com/Carleton-SRCL/SPOT/wiki/Setting-up-the-Laboratory-for-an-Experiment), and any [emergency procedures](https://github.com/Carleton-SRCL/SPOT/wiki/Emergency-Procedures). Always remember that experiments should generally be conducted in pairs, unless you have significant experience.


