During the project I'm starting to lean towards python3, mostly due to the Statistics library which seems the way to go for reading analog values reliable.
It also has a math/division way that is more in sync whith my mind (not returning integer values like 1 when doing 3/2).

My internal branch is now on python3, to make it work all print statements was change from
print "text" + value
to
print("text + value")

The Adafruit setup for the Motor HAT and MCP3008 and the gpio library needs to be re-setup, they seems to run fine along python2.7 and nothing seems to need any upgrades, just run it in you existing directories.

sudo aptitude install python3-rpi.gpio python3-pip python3-dev
Adafruit-Motor-HAT-Python-Library/&&sudo python3 setup.py install
cd ../Adafruit_Python_MCP3008/&&sudo python3 setup.py install

and change the shebang in the mower scripts:
#!/usr/bin/python
to
#!/usr/bin/python3

Things will get in order here later.