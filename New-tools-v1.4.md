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

Intel Aero OS Image 1.4 features Docker, which allows the user to spawn containers based on official docker images provide by upstream projects and companies. This guide contains a list of commands considered useful for developers to explore the feature on Intel Aero. For a more comprehensive guide for docker, please check [the official get started guide](https://docs.docker.com/get-started/)

### Allow a container to access the network 

To allow docker to forward IPv4 and thus allow a container to communicate with the network, you can choose between:

1. **enable ip_forward by default** so all containers will have access to the network: `sysctl -w net.ipv4.ip_forward=1` on the root console

2. **Keep ip_forward disabled by default** and use the parameter `--net=host` in your docker run calls for containers that should have access to the network.


### Starting a docker container

The docker command line tool allow the management of containers.
The run command with parameters --interactive (-i) and --tty (-t) opens a console session within
the container environment. The run command requires a docker image name in order to create
a new container. The following example shows the execution of a container based on Ubuntu
16.04:

`$ docker run --privileged -it ubuntu:16.04`

The parameter --privileged grants full access to host devices mapped by the host Linux Kernel (i.e. hardware connected to the board). 
Notice the first execution of run will download a docker image to satisfy the request for a new
container.
After that, an Ubuntu 16.04 environment will be available, providing commands such as apt for
package management, etc.
To exit a container, simply use Ctrl+d or execute the exit ​command. When you exit a container,
all of the modifications you have done inside *will be lost* unless you explicitly save the state
(more info below).
To find a list of docker images available, check https://hub.docker.com/search/.
Useful commands:

* `docker images` will list existing docker images;

* `docker ps` will list the containers currently in execution. The values in column
“CONTAINER ID” can be used to execute other docker commands

* `docker commit <CONTAINER ID>` will save the existing state of a running container
into a new image, this needs to be run outside of a docker instance, so if you are already
inside of one you can ssh back into the drone by running: ssh 172.17.0.1. You can also
have multiple ssh connections to aero, leaving one inside the docker container and
another on the host. The screen command on the host also works, so you can multiplex
a single connection

* `docker exec -it <CONTAINER ID> bash` can be used to have multiple terminals inside
the container - or you can install screen inside the container and multiplex a single
terminal. Note the screen shortcuts for screen will conflict if you use both on host and
container

* `docker commit <CONTAINER ID> <CUSTOM_IMG_NAME>` allows you to store the current state of a container. It generates a docker image that can be used for next executions with all customization you did.

* `docker save CUSTOM_IMG_NAME > customimgname.tar` This command exports the docker image named CUSTOM_IMG_NAME to a tar file, allowing that docker image to be transferred to another system, where it can be loaded using `docker load customimgname.tar`. 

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

