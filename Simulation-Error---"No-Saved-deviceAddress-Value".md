If a simulation fails with the following error:

![image](https://user-images.githubusercontent.com/68435427/158810523-8af493de-66b5-4bc9-95cf-1584e1151605.png)

The most likely issue is that simMode is set to 0, so the simulation is trying to run certain blocks that can only be used in compiled code. This can likely be solved by:

- Saving the Simulink diagram
- Running the initializer script again
- Running the simulation again
