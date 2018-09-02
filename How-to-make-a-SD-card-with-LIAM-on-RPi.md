Written by Niels Jalling

Update by Martin 2008-09-02 (congrats on your 49:th birthday, Internet!):
I'm currently switching to python3 but is not in sync here.
Please read https://github.com/ternary-se/LIAM-on-RPi/wiki/Memory-lane---python3 to get prepared.

This guide tells how to make a SD-card with Raspbian Stretch Lite.
The graphical desktop is not installed so only a 4GB SD-card is needed. 

Download the latest "Raspbian Stretch Lite" from https://www.raspberrypi.org/downloads/raspbian/

Unpack and burn the to a SD-card using for example Win32DiskImager.

You have to enable SSH-access before installing the SD-card in the RaspberryPi. 
Enabling SSH is done by creating a file in the root directory of the SD-card and an 
easy way to create the ssh-file is as follows.

Open a DOS session (windows-key and type cmd)

then at the DOS-prompt you type:

echo > ssh

(exit to close window)

that's it and now you can move the SD-card to the RaspberryPi; connect a wired network and power.


To use the RaspberryPi in a lawn mower we need a WiFi connection.

You can find the IP-address of the Pi in your router.

Connect using a simple terminal for example putty.
Username and password is pi and raspberry

Create Wifi network on the Pi

Execute this command that starts the nano editor as the root user:

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

And add the following at the end of the file:

network={
    ssid="YourNetworkSSID"
    psk="YourNetworkAccessCode"
}


save file <ctrl-x> y

And restart network:

wpa_cli -i wlan0 reconfigure


Then get the latest files for the Raspbian operating system:

sudo apt-get update
sudo apt-get upgrade

I normaly install MidnightCommander which is a very good textbased file- and directory browser.

sudo apt-get install mc

Then we should enable some interfaces namely I2C og SPI and it is done using the Raspberry 
configuration tool.

sudo raspi-config

select menu "Interfacing Options"
SPI and then select enable
I2C enable 

Then it is a good idea to reboot RaspberryPi

sudo reboot


Log on to the pi after reboot either via cable or WiFi.

Now it is time for installing python and required libraries for the LIAM-on-RPi.

First Python:

sudo apt-get update
sudo apt-get install build-essential python-dev python-pip python-smbus git

Then adafruit motor hat

git clone https://github.com/adafruit/Adafruit-Motor-HAT-Python-Library.git

cd Adafruit-Motor-HAT-Python-Library

sudo python setup.py install

cd

And the adafruit mcp3008 library:

git clone https://github.com/adafruit/Adafruit_Python_MCP3008.git

cd Adafruit_Python_MCP3008

sudo python setup.py install

cd 

And the Adafruit GPIO library
git clone https://github.com/adafruit/Adafruit_Python_GPIO.git
cd Adafruit_Python_GPIO
sudo python setup.py install
cd 


The above setup only has to be done once.


So now we are ready to get the LIAM-on-RPi software

git clone https://github.com/ternary-se/LIAM-on-RPi

cd LIAM-on-RPi/

Unpack the python code:

tar -xvzf spaghetti_code-mower-robot.tar.gz

Change directory
 
cd spaghetti_code-mower-robot

And start the LawnMower

python mbCurrentRobottest
Distance measurement in progress...
Waiting for sensors...
0
I should probably stop now
0
I should probably stop now
.
.
.
.

TBD:
Autostart of LIAM-on-RPi after RaspberryPi boot.