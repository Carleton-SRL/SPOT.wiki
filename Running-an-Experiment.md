Assuming you have successfully performed a simulation and the system behaves as expected, you are now ready to try an experiment. This page will describe the procedure that must be generally followed to conduct an experiment using SPOT.

1. Follow [laboratory preparation procedures](https://github.com/Carleton-SRCL/SPOT/wiki/Setting-up-the-Laboratory-for-an-Experiment) to fold the table cover, clean the table, and clean the platform pucks. Recall that to clean the pucks, the platforms must have Pucks ON (this allows air to flow through the air bearings). The float controls are located on the right-hand side of the GUI, under the Experiment panel, and swapping between platforms is done by changing tabs (RED Controls/BLACK Controls):

![Right side of the GUI](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/PlatformControls.png)

2. Once the platforms have been prepared, ensure that **both platforms have air flowing through the bearings**, i.e. that "Pucks ON" has been clicked.
3. Carefully place the RED and/or BLACK platform on their approximate initial positions as defined in the Run_Initializer.m for your project. 

* **If you do not position the platforms near their initial locations, they will attempt to get there during Phase #2 of the experiment. If their initial location is far enough from their drop location, they will overshoot and could potentially fall of the table. Be vigilant!**

4. After placing one platform, ensure that you have clicked Pucks OFF in the GUI, so that the platform sits down on the table and does not move. Once the first platform is in position, you may place the second platform. 

5. Going back to the GUI, there are a few other tools that can be useful before running an experiment:

* "Fire Thrusters" runs the thruster check experiment for the selected platform. This will fire the thrusters one-by-one in the the correct order of 1-8. If any thrusters fire out of sequence, then there will be problems with the control mixer.
* "Ping RP3" sends a ping to the Raspberry Pi. If communication can be successfully established, then the light will turn green and a message indicating a successful ping will appear in the message box below. If the ping fails, then there is likely a communication issue. Try to remote into the RP3, and if that fails, attempt a reset. As a last resort, you can plug in the RP3 into a display using HDMI.
* "Open CMD Shell" opens up the RP3 command shell, allowing you to interact directly with the RP. This can be useful for debugging.

6. Once you are satisfied with your experiment setup, you must click "Deploy Code". The output will be shown in the MATLAB Command Window. This is a long and tedious process, and only get's longer with more complex code. You will have to be patient, as this can take anywhere from 5-10 minutes per deployment. You must click "Deploy Code" for all platforms involved in the experiment. In other words, deploy the code to RED, and then tab over the BLACK Controls and deploy the code to BLACK.

7. When the code has been deployed successfully, as indicated in the Command Window, you are ready to start the experiment. Communicate with your lab partner regarding what you expect to happen, and ensure that all sides of the table are covered by someone. In an emergency, hit the E-Stop first, grab the platforms, and then stop the experiment.

8. To start an experiment, click on the "Start Experiment" button. As soon as you press the button, you should see the PhaseSpace cameras light up and establish a connection. The LEDs on the platforms should turn on. If the LEDs do not turn on **for both platforms** within 20 seconds, terminate the experiment.

9. If the LEDs all turn on, then the experiment will start approximately 10 seconds after the lead platform has established a connection. The platforms should:

* Start floating.
* Navigate to their initial positions.
* Hold that position, turn off the pucks, then turn them back on (to ensure zero velocity at the start of the experiment phase).
* Perform the important part of the experiment.
* Go to the home position as defined in the initializer.
* Turn off the pucks, and slowly spin down the reaction wheel (if it was used).

10. Once the platforms have stopped floating, you can terminate the experiment by clicking on the "Stop Experiment" button. If the experiment has been successfully ended, the LEDs will turn off. 

11. Once the LEDs are OFF, **only now can you save the experiment data**. If you try to save the data too early, you will corrupt and lose the data. When you click on "Save Experiment" it will grab the .mat files from both the RED and BLACK platforms, and will save them in separate folders under Saved Data. A short video demonstrating this process is located here: https://youtu.be/ntCqurUpT-k

Congratulations! You've completed your first experiment! You can load in the .mat files to see your data, which is stored in the variable _rt_dataPacket_. 