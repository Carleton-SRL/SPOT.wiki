The power system is responsible for delivering 5 V and 12 V to the various on-board components. A 24 V, 10 Ah battery supplies power, in parallel, to a 5 V and a 12 V voltage regulator. The 5 V regulator has a throughput of 30 W, which is used to power the [on-board computers](https://github.com/Carleton-SRCL/SPOT/wiki/Raspberry-Pi-Hardware-Setup), [cameras](https://github.com/Carleton-SRCL/SPOT/wiki/Vision-Subsystem), and other sensors. The 12 V regulator can output 350 W of power, which is used to drive the [solenoid valves](https://github.com/Carleton-SRCL/SPOT/wiki/Propulsion-Subsystem#solenoid-valve-actuation), [reaction wheel](https://github.com/Carleton-SRCL/SPOT/wiki/Reaction-Wheel-Subsystem), [robotic arm](https://github.com/Carleton-SRCL/SPOT/wiki/High-Level-Robotic-Manipulator-Control), and any future 12 V components. Push terminals are installed for each voltage level, such that adding a new component requiring power is a trivial task. Cables are run to the upper and lower decks that provide 12 V and 5 V of power, so that any component on any deck can access power. The components used in the power subsystem are listed in the Tables below. 

Table B1 gives some updated parts from the build of BLUE in 2022. For example, the Battery Charging Plug may use either the SC1381-ND or the SC1382-ND parts (updated due to a lower shipping time at the time).

![Power subsystem components](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/power_Table_A8.png)


![Power subsystem components 2](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/power_table_b1.png)


The following Figure shows the main components how they are installed on the avionics deck of the spacecraft platforms. 

![Avionics deck](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/power_avionics_annotated.jpg)

A control panel was designed that has a main power switch, as well as status LEDs. An Arduino Mini microcontroller is installed on the control panel and provides some basic functionality to the platform. It acts as a battery monitoring computer. It does this by measuring the voltage across a voltage divider on the 24 V battery line, such that the battery voltage is scaled to a range readable by the Arduino Mini. When the battery voltage drops below 23.8 V, a yellow light on the control panel is illuminated, signaling to the operator that the battery needs to be charged shortly. A charging port is incorporated into the control panel, such that no disassembly is required to charge the battery. If the operator does not charge the battery as it continues to drain, the Arduino Mini will trigger the emergency stop and repeatedly flash the low battery LED when the battery voltage drops below 23.3 V. This is for safety, as when the battery voltage drops too far, the battery circuitry cuts power suddenly. By triggering the [emergency stop](https://github.com/Carleton-SRCL/SPOT/wiki/Emergency-Stop-System), all non-critical components are safely stopped. A schematic of the power system is shown in the Figure below.

![Power diagram](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/power_electrical_drawing_KH.jpg)

An updated version of the power system is given below with the following changes:
* includes specifics on the circuitry for the Control Panel
* corrects direction of MOSFET from previous version
* updated with Jetson Xavier NX as main computer, with relevant GPIOs highlighted
* updated GPIO resistors to represent current configuration (1k Ohm instead of 10k Ohm)
* modified 22k Ohm pulldown resistor for thruster GPIOs to span GND instead of the e-stop MOSFET drain

![Power diagram updated](https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/fig-electricaldiagram-Jetson.png)

The power subsystem is significantly overdesigned, due to the overall platform design changing so rapidly after the power subsystem was purchased. This is convenient for the operator, as the batteries last a very long time between charges. Also, there is a lot of additional capacity for future components to be added. 

## Images of Implementation

Below are images of the front and back of BLUE's control panel, for reference, of how the electrical schematic was implemented. The circular hole leaves room for the battery charging jack, and the rectangular hole leaves room for the rocker switch. A model of the breadboard used on the bottom deck for power the solenoids using MOSFETs is also provided below.

<img src = "https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/control-panel-BLUE-1.jpg" width = "600" />
<img src = "https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/control-panel-BLUE-2.jpg" width = "600" />

<img src = "https://github.com/Carleton-SRCL/SPOT/blob/main/Pictures/fig-thrusterbreadboardmodel.png" width = "900" />


