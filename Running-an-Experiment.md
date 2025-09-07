Assuming you have successfully performed a simulation and the system behaves as expected, you are now ready to try an experiment. This page will describe the procedure that must be generally followed to conduct an experiment using SPOT.

1. Turn on the platforms that you plan to use in the experiment. This is done using the power panel on each platform:

![image](https://github.com/Carleton-SRCL/SPOT/assets/68435427/b605ebb8-98d4-4978-928c-cfcc6afea8b0)

2. Once the platforms are on, ensure that the LED on the power panel is BLUE, as shown in the above image. This indicates that the platform has good communication with the emergency stop button, and that the emergency stop is not engaged.

3. Return to the ground station and the SPOT GUI. You may now navigate to the `Direct Hardware Control` tab. In this tab, users can directly control each of the platforms. Click on the `Step #9: Establish Connection with Selected Platforms` button. This will open communication with the platforms that you selected in the `Initialize Parameters` tab. If successful, you will see the indicator next to the button go green. **At this time, this is not a real-time ping and thus you will not be notified if the connection is lost.**

<img width="1482" alt="image" src="https://github.com/user-attachments/assets/9ea2f3c8-d142-4e1b-8ec6-b6492f435e27" />

4. At this point, the live controls for all of the selected platforms should be enabled, as shown:

<img width="1480" alt="image" src="https://github.com/user-attachments/assets/bece71d6-917f-470d-bc12-1081e29de62e" />

Each of the platforms has the same controls (though BLACK has a few additional ones):

* `Pucks On`: This actuates the valve for the air bearings, which allows the platform to float on the table.

* `Pucks Off`: This turns off the air bearings, causes the platforms to no longer float on the table.

* `Ping Jetson Xavier`: This uses the "ping" command to check if the platform computer is properly turned on. If the computer can be pinged, then the LED will illuminate.

* `Fire Thrusters in Sequence`: This button fires the 8 thrusters on the platform in order (1,2,3...).

* `Cycle GPIOs ON/OFF`: This button cycles the enable state for all of the GPIO pins. This is good for debugging.

* `Open Remote SSH Command Shell`: This button establishes a remote connection via SSH to the target platform. From this terminal, you can send any Linux commands you normally would if you were directly controlling the Jetsons.

For the `BLACK` platform specifically, it also has buttons for:

* `Magnet On`: This turns ON the electromagnet currently on BLACK.

* `Magnet Off`: This turns OFF the electromagnet currently on BLACK.

There is also an `Extras` panel, which contains the following options:

* `Empty /MATLAB_ws/`: This button clears out the MATLAB workspace folder on the Xavier, and this is good for making room. Over time, experiments can start to clutter the Xavier. If the time it takes for files to copy over during the build process starts to get very long, it is likely time to clear out the Xavier.

* `Empty /ExperimentSoftware/`: This button is a step above the MATLAB folder and should be reserved primarily for troubleshooting.

* `Post-Process Saved Data Folder`: This button will clean up your saved data folder by combining datasets from RED, BLACK, and BLUE, since normally each platform has it's own data set.

> [!CAUTION]
> In either case, pressing these buttons will delete all data currently on the platforms. Ensure you have your data backed up before pressing them.

5. Follow [laboratory preparation procedures](https://github.com/Carleton-SRCL/SPOT/wiki/Setting-up-the-Laboratory-for-an-Experiment) to fold the table cover, clean the table, lift the table barriers into place, and clean the platform pucks. Recall that to clean the pucks, the platforms must have Pucks ON. Also ensure you have read and understood the [emergency procedures](https://github.com/Carleton-SRCL/SPOT/wiki/Emergency-Procedures) prior to using the platforms and air compressor. Always remember that experiments should generally be conducted in pairs, unless you have significant experience.

6. Once the platforms have been prepared, ensure that **all active platforms have air flowing through the bearings**, i.e. that "Pucks ON" has been clicked.

7. Carefully place the active platforms on their approximate initial positions as defined in the GUI. 

> [!WARNING]
> **If you do not position the platforms near their initial locations, they will attempt to get there during Phase #2 of the experiment. If their initial location is far enough from their drop location, depending on your gains there may be an overshoot. Although with the barriers installed, the platforms should not fall off, it is still bad practice to let them collide with the barrier.**

8. After placing one platform, ensure that you have clicked Pucks OFF in the GUI, so that the platform sits down on the table and does not move. Once the first platform is in position, you may place the second platform, then the third (if required).

8. Once you are satisfied with your experiment setup, you can now move on to the `Setup & Run Experiments` tab. In this tab, you have all of the controls and visuals you need when running an experiment. Note that you also have a button called `Step #9: Establish Connection with Selected Platforms`; this button is identical to the one in the `Direct Hardware Control` tab (they call the same function in the backend). You do not need to press it again unless you have lost communication with the hardware.

<img width="1479" alt="image" src="https://github.com/user-attachments/assets/01dc80b9-8a2b-4233-8a78-7122d20df70d" />

9. There are four main panels on this tab of the GUI: `Experiment Controls`, `Live Animation Options`, `Real-Time Data`, and `Real-Time Visualization`. Users should start with the `Experiment Controls` panel. Inside this panel, you have a button called `Build Code`. When you are ready to deploy your Simulink diagram, simply click this button. This process can take anywhere from 1 to 10 minutes depending on the complexity of your code. The default template should compile in about about 2 minutes (usually). You can monitor the progress of the build procedure in the MATLAB command window. Any errors will also appear here.

<img width="1480" alt="image" src="https://github.com/user-attachments/assets/404e98c8-a148-495f-8f36-e105efaef692" />

If the code has built successfully, you should see a message similar to this in the MATLAB Command Window:

<img width="1233" alt="image" src="https://github.com/user-attachments/assets/f9d58564-b2cf-4876-922e-35eb35cd1b3b" />

10. Assuming the code has built properly, the next step is to enable the PhaseSpace cameras. The toggle to do so is located right below the `Build Code` button. Set the toggle for PhaseSpace Cameras to `On`. You should see the cameras light up, and after a few seconds the LEDs on the platforms should illuminate. Once the cameras are connected, you will also notice a few other things. Below the Experiment Controls panel is a `Real-Time PhaseSpace Data` panel. This panel allows users to see real-time data from the experiment, which can be useful for troubleshooting. With the live data enabled, you will also get a real-time visualization of the experiment in the `Real-Time Visualization` panel. If you want to disable real-time data, just toggle the `Enable Real-Time Telemetry` switch to `Off`. 

> [!NOTE]
> When running an experiment, sometimes [the LEDs on a platform do not turn on](https://github.com/Carleton-SRCL/SPOT/wiki/Experiment-Issue-%E2%80%90-LEDs-on-platform(s)-not-turning-on-(or-finicky-connection)). If this happens, then the following steps must be followed. This is not a frequent occurrence, but it does happen occasionally. You may need to:
> * Turn on the Microdriver by pressing and holding the white button until the yellow LED on the Microdriver illuminates. 
> * More frequently, the Microdriver will go to sleep. When this happens, press the white button briefly (i.e. do not hold it down) until the yellow LED illuminates and starts flashing rapidly.

11. Once the cameras are ON and the code has been deployed, you are ready to start the experiment. Communicate with your lab partner regarding what you expect to happen, and ensure that all sides of the table are covered by someone. 

> [!WARNING] 
> **If the platforms start to do anything unexpected, your first priority is to get control of them. Even at full thrust, holding the platforms still is easy. Once you are sure the platforms will not collide with the barrier, you can have someone press the e-stop, and then you can stop the experiment.**

12. To start an experiment, click on the "Start Experiment" button. As soon as you press the button, the internal clock for the experiment will start counting up. By default, the platforms should:

* Start floating after 10 seconds (Phase #0);
* Hold a float for 5 seconds (Phase #1);
* Navigate to their initial positions over a period of 40 seconds (Phase #2);
* RED \& BLUE will track a circle around the center point of the table while BLACK spins in the center at a constant rate, all over 170 seconds (Phase #3);
* Go to the home position over a period of 30 seconds (Phase #4);
* Hold the home position for a period of 20 seconds (Phase #5);
* Turn off the pucks and thrusters;

13. Once the platforms have stopped floating, you can terminate the experiment by clicking on the `Stop Experiment` button. If the experiment has been successfully ended, the LEDs will turn off. 

> [!TIP] 
> **If ever the GUI becomes unresponsive, you can force whatever is holding it up in the background to end by pressing `Ctrl-C` in the MATLAB Command Window.**

14. Once the LEDs are OFF, **only now can you save the experiment data**. When you click on `Save Experiment` it will grab the CVS files from the platforms (ExpLog.csv), will import them into MATLAB, convert them into timeseries, and will save them in separate time-stamped folders under Saved Data. Congratulations! You've completed your first experiment! But there are a few extras to discuss that can help you during experiments. In the `Real-Time Data` panel, you may notice the `Open Log` button. This is a new feature (as of 4.1), and if you click on it during an experiment it will open a log window:

<img width="586" alt="image" src="https://github.com/user-attachments/assets/c54527a3-295d-4dee-8448-c8a164b63e45" />

This log window will receive a constant stream of messages from the Simulink diagram while it is running. These messages are completely editable by the user by changing was string is sent to the corresponding `Memory Store Block`:

<img width="426" alt="image" src="https://github.com/user-attachments/assets/faf1892b-4564-4728-9580-716f5884eacb" />

All messages must start with either `Chaser: `, `Target: `, or `Obstacle: ` as this will determine which log window the messages appear inside. After the initial platform identifier, any string is allowed. For example, `Chaser: Now entering experiment phase` is a valid message. By default, the messages being sent indicate the current active phase. But this tool should prove valuable for debugging experiments.

## Next Steps

You can load in the .mat files into the `Data Inspector` to see your results at a glance. Feel free to write your own visualization script though!

To generate professional looking plots/animations of your experiment/simulation data to be published in conference papers, journal papers, or for presentations, see the example scripts for [plotting functions found in the GetStarted repo](https://github.com/Carleton-SRCL/GetStarted/tree/main/PlottingFunctions).

If you run an experiment and it does not behave like the simulation, do check the `Frequently Asked Questions` section of this Wiki (located on the [HOME](https://github.com/Carleton-SRCL/SPOT/wiki) page). You may find that your issue is known and has a workaround or an explanation.

If this is the end of the day and you need to clean up, follow the [shutdown procedure](https://github.com/Carleton-SRCL/SPOT/wiki/Platform-Shutdown-Procedure) and [end of day cleanup](https://github.com/Carleton-SRCL/SPOT/wiki/End-of-Day-Procedures). As a courtesy to fellow researchers, please refill air tanks at the end-of-day if someone else is scheduled to use the lab the following day - only do so if you have been properly trained to use the air compressor.

> [!IMPORTANT] 
> If you noticed off-nominal behaviour of the laboratory, please update the [Current Laboratory Status](https://github.com/Carleton-SRCL/SPOT/wiki/Current-Laboratory-Status) page or report the behaviour so that others may be notified and repairs may be scheduled.

**[Click here to go HOME](https://github.com/Carleton-SRCL/SPOT/wiki)**