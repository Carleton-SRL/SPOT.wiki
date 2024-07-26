# Introduction

This wiki page aims to help SRCL converge on a common technique for obtaining velocity and rate estimates for SPOT experiments.  This convergence will be achieved through competition.

## Competition categories

The competition features two distinct categories: real-time solutions and post-processed solutions.

### Real-time solutions

![Simulink logo (Wikipedia Commons](https://upload.wikimedia.org/wikipedia/commons/thumb/3/36/Simulink_Logo_%28non-wordmark%29.png/240px-Simulink_Logo_%28non-wordmark%29.png)

These solutions must run onboard a SPOT platform and will only produce velocity estimates based on _past_ data.

### Post-processed solutions

![MATLAB logo (Wikimedia Commons)](https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Matlab_Logo.png/268px-Matlab_Logo.png)

These solutions can use the additional computational power and functionality of a MATLAB analysis environment and can produce velocity estimates based on an entire experimental run.

## Measurements

It is assumed that PhaseSpace measurements are the primary source of position and rotation information for $x$, $y$, and $\theta$.  

Methods which can incorporate additional measurements (e.g., lidar, stereo vision) will also be considered, provided that (a) they are capable of producing estimates without the additional measurements, and (b) the additional measurements consistently improve estimate accuracy. 

# Candidate methods

## Reduced-order observer (Adam V.)





