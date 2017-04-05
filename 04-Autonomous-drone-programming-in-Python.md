# [Why Python](#why-python)

Python is a scripting language highly appreciated in the world of scientific and robotics software developers. Examples of Python libraries of interest:
- 3DR released [DroneKit-Python](http://python.dronekit.io/), to manage the Flight Controller over MAVLink protocol.
- [PyOpenCV](https://pypi.python.org/pypi/pyopencv/), to handle simple computer vision.
- [PyVISP](https://github.com/pierre-rouanet/pyvisp), to facilitate advanced computer vision.
- [ROSPy](http://wiki.ros.org/), to manage the ROS robotics framework from Python.

That's why we think it is a good solution to prototype quickly and efficiently.

# [DroneKit hello world](#dronekit-hello-world)
## Installing
Supposing your are using Ubuntu 16.04 on Intel Aero:
* Install the Ubuntu packages, code samples and Python packages
```shell
sudo apt-get install python-pip python-dev python-numpy python-opencv python-serial python-pyparsing python-wxgtk3.0
git clone https://github.com/dronekit/dronekit-python.git
sudo pip install dronekit
sudo pip install dronekit-sitl
sudo pip install MAVProxy
```
## Hello World - SITL simulator
Before we starting interacting with the real Intel Aero Flight Controller and sensors/GPS, we can start using a software-simulated FC called SITL. Here's how to run the (DroneKit demo)[http://python.dronekit.io/examples/vehicle_state.html] script:
```shell
cd dronekit-python/examples/vehicle_state
python vehicle_state.py
```
The script will send various MAVLINK messages to the simulated FC and get data back.

## Hello World - Intel Aero Flight Controller
If you have the Intel Aero Flight controller, the /dev/ttyS0 is a serial link to it.
This serial port can be exposed as a network device with a "mavlink proxy".
Your python script with interface with the proxy, but the proxy can also send/receive mavlink messages over the network to QGroundControl or a logger. That's better than using the serial port directly from Python.
```shell
# run as root
cd
sudo su
apt-get install cu setserial
chmod 666 /dev/ttyS0
dmesg |grep ttyS0
# example output: [    1.677027] 00:01: ttyS0 at I/O 0x3f8 (irq = 4, base_baud = 115200) is a 16550A
setserial -g /dev/ttyS0
# example output: /dev/ttyS0, UART: 16550A, Port: 0x03f8, IRQ: 4
mavproxy.py --master=/dev/ttyS0 --baudrate=57600 --out=127.0.0.1:5005
cd dronekit-python/examples/vehicle_state
python vehicle_state.py --connect 127.0.0.1:5005
```

## First flight
by position

## Automatic flight

## Google Earth defined plan
gpsbabel

# [Camera access](#camera-access)
## RS output
## Gstreamer command line
## Gstreamer HLS streaming
## Remote gstreamer configurator
## VGA camera output

# [Computer vision basics](#computer-vision-basics)
## PyV4l2
## PyOpenCV Hello world
## Python RS hello world

# [Advanced computer vision](#advanced-computer-vision)
## PyOpenCV face detection
## Python RS OTC anticol
## Python VISP

# [IO access](#io-access)
## Python libraries
We'll use mraa, upm and python-periphery:
```shell
sudo add-apt-repository ppa:mraa/mraa
sudo apt-get update
sudo apt-get install libmraa1 libmraa-dev mraa-tools python-mraa python3-mraa python-upm python3-upm 
pip install python-periphery
```
## Intel Aero board LEDs
There's a multicolor LED on top of the board (if the board is in the enclosure, you can see the light from  the white cable hole), and an orange LED under the board.
And here is a sample code to test all the colors:

```python
import time
from periphery import GPIO

print "Top LED Blue"
gpio = GPIO(403, "out")
gpio.write(bool(1))
time.sleep(1)
gpio.write(bool(0))
gpio.close()

print "Top LED Green"
gpio = GPIO(397, "out")
gpio.write(bool(1))
time.sleep(1)
gpio.write(bool(0))
gpio.close()

print "Top LED Red"
gpio = GPIO(437, "out")
gpio.write(bool(1))
time.sleep(1)
gpio.write(bool(0))
gpio.close()

print "Bottom LED Orange"
gpio = GPIO(507, "out")
gpio.write(bool(1))
time.sleep(1)
gpio.write(bool(0))
gpio.close()
```


## CAN
The Intel Aero Compute Board includes a MCP2515 CAN controller and MCP2562 CAN transceiver. The controller is connected to the Atom processor via the SPI interface on bus 1 (SPI1) chip select 0 (CS0). It can be accessed via spidev as /dev/spidev1.0.

https://github.com/doceme/py-spidev

