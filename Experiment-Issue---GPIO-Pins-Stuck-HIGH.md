# Problem 

* One or more GPIO pins are stuck HIGH despite a hardware reboot. Cycling the state of the pins does not help.

# Solution 

* Simply power down the hardware, remove the power input, and wait 5 minutes. After 5 minutes, plug the power back in and then turn the platform back on. The pins should be reset.