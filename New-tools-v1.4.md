# Intel Aero OS Image [1.4](https://github.com/intel-aero/meta-intel-aero/releases/tag/v1.4)

## Connecting as client mode to WiFi

As part of this update we have switched the default networking stack to be based on top of
connman. To switch WiFi to client mode and connect to internet you can connect a monitor and
keyboard to setup this. Connecting via usb also works and is tested on Linux and Mac OS X.
After connecting to the board, follow these steps:
1) Log in as the default root user on the drone;
2) Run the application `connmanctl`, you will enter the connmanctl CLI which will be
presented with the `connmanctl>` prompt;
3) If you run the command ``technologies``, it should display WiFi as being Powered and
Tethering (AP mode) as True;
4) Disable AP mode by running: `tether wifi off`
5) Enable the agent to allow typing a password: `agent on`
6) Scan for existing WiFi connections by running: `scan wifi`
7) After it shows scan as completed, list the connections found by running: `services`
8) Choose which connection you want to use and take a look at the second field there, the
connection id, you will use it on the next command (and remember you can use tab
completion so you don't have to type everything, or better just to copy and paste the
connection id on the command below);
9) Run the command: `connect wifi_<connection id>​`, in which <connection id> should be
replaced by the id of the network you found above.
10) If everything went ok, you should be connected now and can exit connmanctl (`ctrl-d`​, or
`quit`). Test your connection by pinging a known web page: `ping www.intel.com`


## Docker

[Content moved to this section](https://github.com/intel-aero/meta-intel-aero/wiki/08-Aero-Network-and-System-Administration#sysadmin-docker-introduction)

### Using ROS:

Download and run the ROS container:
`$ docker run -it --privileged ros`

Install missing ROS packages:
`$ apt-get update`

`$ apt-get install ros-kinetic-mavros`

It’s recommended to install some other utilities to check IP connectivity:
`$ apt-get install iproute2`

Once you install everything you need, commit the changes on the host ​so you don’t need to do
it all again later:

`$ docker commit <container id> mycontainers/ros`

You can also cleanup “temporary” states you may have created by entering and exiting the
container multiple times. The second command should be only executed if there are images to
remove:
`$ docker images -f dangling=true`
`$ docker rmi $(docker images -f dangling=true -q)`

Then on the RTF you can already communicate with AeroFC. For testing purposes, you need 3
terminals. Assuming you are using “screen” on the host and have one with docker running, you
need more 2:

`$ docker exec -it <CONTAINER ID> /ros_entrypoint.sh bash`

… create another window on screen

`$ docker exec -it <CONTAINER ID> /ros_entrypoint.sh bash`

check the section above to see options on how to multiplex several terminals inside the
container. In order to

##### Terminal 1
`$ roscore`

##### Terminal 2
`$ rosrun mavros mavros_node _fcu_url:=tcp://172.17.0.1:5760 _system_id:=2`

##### Terminal 3
`$ rostopic list`

`$ rostopic echo <topic>`

