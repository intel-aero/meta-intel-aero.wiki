# [Why Python](#why-python)

Python is a scripting language highly appreciated in the world of scientific and robotics software developers. Examples of Python libraries of interest:
- 3DR released [DroneKit-Python](http://python.dronekit.io/), to manage the Flight Controller over MAVLink protocol.
- [PyOpenCV](https://pypi.python.org/pypi/pyopencv/), to handle simple computer vision.
- [PyVISP](https://github.com/pierre-rouanet/pyvisp), to facilitate advanced computer vision.
- [ROSPy](http://wiki.ros.org/), to manage the ROS robotics framework from Python.

That's why we think it is a good solution to prototype quickly and efficiently.

# [DroneKit hello world](#dronekit-hello-world)
## Installing
In this doc we'll use the default Yocto build on the RTF Drone, and Ubuntu on the Compute Board.

In both cases, we propose you login with ssh to the board over the network. If you are not familiar with command line editing, you can edit on your workstation and send the file with scp for local execution.

### Yocto on the RTF Drone
```shell
pip install dronekit
```

### Ubuntu on the Compute Board
Supposing your are using Ubuntu 16.04, install the Ubuntu packages, code samples and Python packages
```shell
sudo apt-get install python-pip python-dev python-numpy python-opencv python-serial python-pyparsing python-wxgtk3.0
git clone https://github.com/dronekit/dronekit-python.git
sudo pip install dronekit
sudo pip install dronekit-sitl
sudo pip install MAVProxy
```

## Flight Controller Hello World

### Intel Aero RTF Kit : Intel Aero Flight Controller on Yocto
On the Yocto build, the flight controller is accessible from /dev/ttyS1 and the malink-router is exposing this serial port as a network service on port 5760. That's why (on the RTF Drone with Yocto) your code should connect to the FC using "tcp:127.0.0.1:5760".
```python
from dronekit import connect, VehicleMode

connection_string = "tcp:127.0.0.1:5760"
print("Connecting to vehicle on: %s" % (connection_string,))
vehicle = connect(connection_string, wait_ready=False)
# Please note: wait_ready=False

print "Get some vehicle attribute values:"
print " GPS: %s" % vehicle.gps_0
print " Battery: %s" % vehicle.battery
print " Last Heartbeat: %s" % vehicle.last_heartbeat
print " Is Armable?: %s" % vehicle.is_armable
print " System status: %s" % vehicle.system_status.state
print " Mode: %s" % vehicle.mode.name    # settable

vehicle.close()
print("Done")
```

### Intel Aero Compute Board : SITL on Ubuntu
The Intel Aero Compute Board does not have a Flight Controller included, unlike the Intel Aero RTF drone.
But we can first use a simulated flight controller "SITL", and you'll integrate the flight controller of your choice later.
Here's how to run the (DroneKit demo)[http://python.dronekit.io/examples/vehicle_state.html] script:
```shell
cd dronekit-python/examples/vehicle_state
python vehicle_state.py
```

