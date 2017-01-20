Meta-ROS: _Layer that provides ROS Indigo Igloo services. Provides a cross-compilation build system for common ROS packages._

Details about ROS concepts as well as setting up ROS runtime and development environment can be found and understood from the [conceptual overview](http://wiki.ros.org/ROS/Concepts) and [tutorials](http://wiki.ros.org/ROS/Tutorials)

## Starting up ROS services on the platform

There are a few manual steps to start up ROS services on the platform for now. These will be integrated into the Build and Bring up soon. 

* There are a set of environment variables required for ROS functionality that can be setup using the following shell commands. 

        export ROS_ROOT=/opt/ros/indigo  
        export ROS_PACKAGE_PATH=$ROS_ROOT/share  
        export ROS_MASTER_URI=http://localhost:11311/  
        export LD_LIBRARY_PATH=$ROS_ROOT/lib:$LD_LIBRARY_PATH   
        export PATH=$ROS_ROOT/bin:$PATH  
        export ROS_DISTRO=indigo  
        export PYTHONPATH=$ROS_ROOT/lib/python2.7/site-packages:$PYTHONPATH  
        export ROS_HOSTNAME=localhost  
        export CMAKE_PREFIX_PATH=$ROS_ROOT   
        export ROS_ETC_DIR=$ROS_ROOT/etc/ros     
        touch $ROS_ROOT/.catkin    

Alternatively, they can be copied into a shell script called **setup.sh** and placed under **/opt/ros/indogo/** to be run at startup. 

Once this is done, the basic ROS service can be started as,

        roscore &    
    
## Connecting MavROS to PX4 simulation (running on Ubuntu)

The guide for setting up the PX4 simulation can be found [here](https://dev.px4.io/simulation-sitl.html). Once that is done and rocsore service started on the platform, the mavros main node can be initiated using the standard launch file for PX4 targets, using the command,

        roslaunch mavros px4.launch fcu_url:=udp://@:14556  
Once this is done, various ROS utilities and their activities can be controlled/monitored using **rosservice** and **rostopic echo** calls.        

For example,   

        rostopic echo /mavros/state   
        rostopic echo /mavros/imu/data   
        rostopic echo /mavros/altitude   

to watch topics and the following, say, to make service calls,   

        rosservice call /mavros/set_mode 220 AUTO.TAKEOFF   
        rosservice call /mavros/set_mode 220 AUTO.RTL   





