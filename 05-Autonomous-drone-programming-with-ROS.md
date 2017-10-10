# Why ROS

ROS, or Robotic Operating System, is an open source stack for robotics.
It runs on multiple OSes, but most users would run it on Ubuntu as a lot of interesting ROS packages are available as ubuntu packages.

# How to run ROS

We are explaining how to run a ROS docker (Ubuntu based docker image) on this [ROS Docker page](08-Aero-Network-and-System-Administration#sysadmin-docker-ros).

After that, you're in familiar territory. You can run ROS commands as you're used to. In ROS, drones are controlled using the [MAVROS node](http://wiki.ros.org/mavros). MAVROS is designed to work with MAVLINK compatible flight controllers, but there's several variants. In our case, remember we provide the Intel Aero RTF drone with a PX4 flight controller by default, so please refer to the PX4 variant.

A good intro on MAVROS with Gazebo simulator is kindly provided by [University of California - Merced course UCM-ME190](https://github.com/UCM-ME190/MavRos-takeoff-n-land)

Note: we will soon document how to install Ubuntu on Intel Aero natively and run ROS on this native Ubuntu installation.