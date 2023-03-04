There are a few possible causes for a larger then expected error between your simulation and an experiment. 

* First, note that the experiment will not start until the LEDs have successfully connected. Once the LEDs are connected, this becomes t = 0 seconds in the experiment. Thus, if it take 5 seconds to connect, there will be a 5 second delay between simulated and experiment data. To fix this, you can post-process the data so that it is time aligned properly (either using the timeseries MATLAB function or by simply adding samples). 

* Another culprit could be the mass properties of the platform are wrong, which would cause errors between the simulation and experiment. Check that the mass properties are correct. 

* Lastly, check that the positions of the LEDs are correct relative to the center of mass, and check that the [PhaseSpace calibration has been done recently](https://github.com/TheElectricDream/SPOT/wiki/PhaseSpace-Calibration-Procedure).