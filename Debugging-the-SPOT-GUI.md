# Context

In a perfect world, the graphical user interface for SPOT would never fail, and would be portable across MATLAB versions. Unfortunately, this is not the case. Though it is possible for a GUI developed in one version to be ported to a newer version, it is unlikely to work (for example using the 3.07 GUI in MATLAB 2021a will result in an error around the _.cla_ property for the animation panel...).

# How to Debug

If you need to debug the GUI, it is exactly like any other script. Simply double click on _GUI_v3_0X.mlapp_ and it will open the App Designer:

