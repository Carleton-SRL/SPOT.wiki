If your experiment worked previously, but today one of the platforms is not stable and you did not change anything: This happens occasionally, I've seen many experiments where it works one day and then fails the next day. The most likely culprits are: 

1) The motion tracking system calibration has drifted - refer to the [calibration guide](https://github.com/TheElectricDream/SPOT/wiki/PhaseSpace-Calibration-Procedure); 

2) there has been a change in the mass or inertia. Unless you have added significant weight to a platform, try calibrating the motion capture system. If that fails, change the gains for the PID controller in the Run_Initializer.m script.

It is **highly** recommended that you calibrate the PhaseSpace system every day before you run your experiment for maximum accuracy and precision. However, if you don't calibrate the system for a few weeks it is unlikely to cause significant problems.