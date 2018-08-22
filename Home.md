Welcome to the LIAM-on-RPi wiki!

Electronics specific to this project fork:
* Raspberry Pi, any should work. I use the Zero. Buy Essentials kit and an USB hub if you don't have worked with Zero before
* MCP3008 or MCP3004 AD-converter, follow the "hardware SPI" and make yourself comfortable from https://learn.adafruit.com/raspberry-pi-analog-to-digital-converters/mcp3008
* INA169 power sensor breakout board for obstacle detection https://www.electrokit.com/produkt/stromsensor-ina169/
* Power resistor at about 0.39 ohms to replace R1 on the INA169 board
* 2-4 LM386 boards and coils http://wiki.ardumower.de/index.php?title=Datei:Ardumower_lm386_circuit.png buy or follow at http://wiki.ardumower.de/index.php?title=Perimeter_sender_(English)
* 2-4 EL816 optocouplers, guide here: http://www.lawicel.se/blog/about/arduino-lektion-13-optoisolerade-ingangar/ buy: https://www.electrokit.com/produkt/el816-dip-4-optokopplare/
* A bunch of resistors, preferrably 220 and 2200 Ohms, some potentiometer resistors is handy for testing
* DC and stepper motor HAT for the Pi https://www.electrokit.com/produkt/dc-stepper-motor-hat-for-raspberry-pi/
* A 12-to-5 volts step-down and a micro-USB cable is handy to run the RPi from the 12 volt source. A USB power bank will do the job as well.

Play around with the DC motor HAT and the wheel motors via the tutorials to make sure you get it to work. Do the same for the MCP3008 mentioned above, use a potentiometer resistor and follow the tutorial. You probably get both to work the same evening. The MCP3008 is used to add 8 analog inputs to the RPi, only one used currently: the INA169 current sensor

Replace RS on the INA169 board with the 5 watt power resistor at about 0.39 Ohms. Connect it between the 12 volt power source and the DC motor board. Connect the analog output to a2 on the MCP3008 and run a wheel motor to check if you are able to read the power consumption via a2 at the MCP3008. See files: spaghetti-ina169_bb.png

At this point you are able to run the robot with obstacle detection.

# The BWF sensing (Boundary Wire Fence)

I use the Arduino and LH389 stand-alone from the Liam project for the BWF base station.

I suck at electronics but I managed to get somewhat proper readings using this connection scheme, the amplifiers and coils are bought from Ardumower.de

![BWF Schmitt trigger circuit](https://raw.githubusercontent.com/ternary-se/LIAM-on-RPi/master/SchmittTrigger-AMP-opto-2018-08-19_bb.png)

Fritzing, image and a recipe could be fund here at Github.

This is the third iteration of the BWF sensing circuit and it seems pretty good enough now and is optocoupled so you don't need to bother wether your RPi is using the same ground plane as the BWF circuit or not.

A photo showing the breadboard for better clarity. I hope.
![Scmitt BWF picture](https://raw.githubusercontent.com/ternary-se/LIAM-on-RPi/master/schmitt-breadboard.png)

# Obstacle detection

Obstacle detection is done by measuring the power consumtion on the wheel motors via an INA169 breakout board from Adafruit, the resistor RS is replaced by a 0.39 Ohms power resistor, I guess any value close to 0.39 Ohm will do.

I only made a quick overview of the circuit, hope it is somewhat useful:
![INA169 in theory](https://raw.githubusercontent.com/ternary-se/LIAM-on-RPi/master/spaghetti-ina169_bb.png)

# The Python software

When you played around with the DC HAT you most likely installed the required software, in my case it got located in the ~/Adafruit-Motor-HAT-Python-Library/examples directory. If you not already did it I recommend you to make the bundled RobotTest.py to run your robot first, the mower script is a modified version of this script so by making sure it works before proceeding you will probably get less problems to make the mower hack to work for you.

* Connect the INA169 to MCP3008 input "a2" (See files: spaghetti-ina169_bb.png)
* Connect the right BWF coil amplifier "out" to GPIO24
* Connect the left BWF coil amplifier "out" to GPIO25
* Depreceated: Connect the GPIO-gnd to the bottom pins of the EL816. One gnd pin is sufficient for both coils
* Connect the amplifier gnd screw connectors to GPIO-gnd

If you have the BFW transmitter/base station properly set up and some luck you should be able to run the ./mbCurrentRobotDebugBWF from the examples directory mentioned above.

The values for obstacle detection and inside/outside BWF are hard coded into the script.

# Some utilities

The different hzrek (Herz counter) scripts are somewhat useful for playing with the BWF. The hzrek.2sens shows the values from GPIO24 and GPIO25 in numbers and the hzrek.state.2sens is useful for getting familiar with the "event" of passing the BWF.

All software is enthusiast spaghetti, the electronics are probably crappish but if you want to participate into this project and are reasonable constructive we could have great fun I belive.

You are welcome aboard.