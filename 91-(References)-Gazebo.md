# Intel Aero Simulator

This package contains the necessary files and instructions for use the Intel Aero Dron model in RotorS Gazebo simulator.

Author : Leobardo Emmanuel Campos Macías

![Example simulation](/intel-aero/Documents/raw/master/doc_photos/aero_gazebo.png)
## Requirements

This package depends directly from RotorS simulator, which is a MAV gazebo simulator. For instalation instructions and enable all required packages for ROS - Kinetic or ROS - Indigo please referer to:

	 https://github.com/ethz-asl/rotors_simulator


## Model Instalation

Clone this package 

	$ git clone git@github.intel.com:lecampos/aero_simulator.git
	$ cd aero_simulator

Locate the files in the corresponding route:

	$ cp urdf/* 'ros_ws'/src/rotors_simulator/rotors_description/urdf/
	$ cp meshes/* 'ros_ws'/src/rotors_simulator/rotors_description/meshes/
	$ cp launch/* 'ros_ws'/src/rotors_simulator/rotors_gazebo/launch
	$ cp resource/* 'ros_ws'/src/rotors_simulator/rotors_gazebo/resource

substitute 'ros_ws' with the ROS workspace where RotorS was installed.

## Basic Usage

Launch the simulator with Intel Aero Dron model in a basic world.
 	
 	$ roslaunch rotors_gazebo mav_hovering_example_intel.launch