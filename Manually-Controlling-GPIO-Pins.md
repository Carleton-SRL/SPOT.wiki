Sometimes, it can be convenient to circumvent the GUI and directly control the GPIO pins on the platforms. This can be done using the following commands while being [remotely connected to the platforms](https://github.com/Carleton-SRCL/SPOT/wiki/Remoting-Into-the-Xavier-Computer). In the following sample code, `428` corresponds to the GPIO pin; changing this number will change with pin you are controlling. Here is a map of the pins, taken from this [link](https://jetsonhacks.com/nvidia-jetson-xavier-nx-gpio-header-pinout/):

<img width="295" alt="image" src="https://github.com/Carleton-SRCL/SPOT/assets/68435427/1fbf2468-a36c-4700-97d4-22e0983438ae">

## Enabling Pins

`echo 428 > /sys/class/gpio/export`

## Setting Pin Direction

To write to a pin:

`echo out > /sys/class/gpio/gpio428/direction`

To Read the state of a pin:

`echo in > /sys/class/gpio/gpio428/direction`

## Set Pin State

To set a pin HIGH:

`echo 1 > /sys/class/gpio/gpio428/value`

To set a pin LOW:

`echo 0 > /sys/class/gpio/gpio428/value`

## Checking with Pins are Active

`ls /sys/class/gpio/`

## Disabling Pins

`echo 428 > /sys/class/gpio/unexport`

## Sample Command Script

An example script of commands for enabling and setting all relevant GPIOs to low outputs is given below, which can be copy-pasted into a [Xavier terminal](https://github.com/Carleton-SRCL/SPOT/wiki/Remoting-Into-the-Xavier-Computer). Doing so turns off any random thrusters that may have turned on upon startup.

`ls /sys/class/gpio/` \
`echo 436 > /sys/class/gpio/export`\
`echo 428 > /sys/class/gpio/export`\
`echo 445 > /sys/class/gpio/export`\
`echo 480 > /sys/class/gpio/export`\
`echo 268 > /sys/class/gpio/export`\
`echo 483 > /sys/class/gpio/export`\
`echo 493 > /sys/class/gpio/export`\
`echo 492 > /sys/class/gpio/export`\
`echo 481 > /sys/class/gpio/export`\
`ls /sys/class/gpio/`\
`echo out > /sys/class/gpio/gpio436/direction`\
`echo out > /sys/class/gpio/gpio428/direction`\
`echo out > /sys/class/gpio/gpio445/direction`\
`echo out > /sys/class/gpio/gpio480/direction`\
`echo out > /sys/class/gpio/gpio268/direction`\
`echo out > /sys/class/gpio/gpio483/direction`\
`echo out > /sys/class/gpio/gpio493/direction`\
`echo out > /sys/class/gpio/gpio492/direction`\
`echo out > /sys/class/gpio/gpio481/direction`\
`echo 0 > /sys/class/gpio/gpio436/value`\
`echo 0 > /sys/class/gpio/gpio428/value`\
`echo 0 > /sys/class/gpio/gpio445/value`\
`echo 0 > /sys/class/gpio/gpio480/value`\
`echo 0 > /sys/class/gpio/gpio268/value`\
`echo 0 > /sys/class/gpio/gpio483/value`\
`echo 0 > /sys/class/gpio/gpio493/value`\
`echo 0 > /sys/class/gpio/gpio492/value`\
`echo 0 > /sys/class/gpio/gpio481/value`