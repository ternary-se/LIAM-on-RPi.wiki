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

Replace R1 on the INA169 board with the 5 watt power resistor at about 0.39 Ohms. Connect it between the 12 volt power source and the DC motor board. Connect the analog output to a2 on the MCP3008 and run a wheel motor to check if you are able to read the power consumption via a2 at the MCP3008. TODO: connection image.

At this point you are able to run the robot with obstacle detection.

# The BWF sensing (Boundary Wire Fence)

I use the Arduino and LH389 stand-alone from the Liam project for the BWF base station.

I suck at electronics but I managed to get somewhat proper readings using this connection scheme, the amplifiers and coils are bought from Ardumower.de

Fritzing, image and a recipe could be fund here: http://www.ternary.se/spaghetti/spaghetti-bwf-opto_bom.zip

I get inconsistent results, sometimes it only works *with* the 220 ohm resistor between the two upper pins on the EL816 and sometimes it only works *without* the resistor. Someone with better understanding is urged to come up with a more reliable solution.

# The Python software

