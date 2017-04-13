_This page contains software release notes for Intel Aero Compute Board BSP_

***

## BSP Build Components 
Release Date| BSP Release Version | BIOS Version | OS Version (Git Tag)
---|---|---|---|
Aug-18, 2016 | v01.00.01 | 01.00.03 | v01.00.01
Oct-11, 2016 | v01.00.02 | 01.00.09 | v01.00.02
Nov-01, 2016 | v01.00.03 | 01.00.11 | v01.00.03
Dec-20, 2016 | v01.00.04 | 01.00.12 | v01.00.04
Apr-13, 2017 | v1.2 | 01.00.12 | v1.2

Corresponding files from Download Center:
* BIOS Binary/Capsule: capsule-_\<BIOS Version>_\-r0.core2_64.rpm
* OS Image : intel-aero-image-intel-aero-_\<OS Version>_\.iso

_[Upgrade to Official Release](https://github.com/intel-aero/meta-intel-aero/wiki/Upgrade-To-Latest-Software-Release)_

***

## Release Notes for v01.00.04:

Following is applicable for [Intel Aero Compute Board](https://software.intel.com/en-us/aero/dev-kit):


* Integrated AirMap SDK version 1.8
* Enabled message protocol for Mavros
* Renamed Aero SSID to Aero_\<MAC_Address\>
* Updated LED visual indication to reflect various stages of boot process
* Enabled spidev kernel support for accessing CAN controller on Intel Aero board
* Added support to get version information of BIOS, Linux Image, AirMap and FPGA

Following is only applicable for [Intel Ready To Fly Drone](https://software.intel.com/en-us/realsense/aero)(RTF):
* PX4 firmware updated to enable monitoring of battery voltage
* Replaced MAVLINK bridge with MavLink Router. It uses less CPU and enables features such as broadcasting etc.
* Fixed: WiFi enumeration failure during during cold boot

***
## Release Notes for v01.00.03:

Following is only applicable for [Intel Aero Compute Board](https://software.intel.com/en-us/aero/dev-kit):

* Implemented MavLink bridge between UART and WiFi
* Integrated Intel Aero Compute Board JAM file to connect external PX4 module
* Packages or tools added: 
    * Mavros: Mavlink communication node for ROS 
    * ROS Comm package: ROS communications related packages
* Integrated Aero Flight Controller (PX4) firmware binary as part of ISO
* Added utility to the ISO, which enables update of Aero Flight Controller (PX4) firmware
* Added spidev support for IMU and FPGA

Following is only applicable for [Intel Ready To Fly Drone](https://software.intel.com/en-us/realsense/aero)(RTF):

* Integrated RTF drone FPGA JAM file with following functionality:
    * GPS
    * External compass
* Implemented soft power off button support for RTF drone
* Implemented visual notification of shutdown for Intel Aero board


***
## Release Notes for v01.00.02

* Packages or tools added:
    * AirMap SDK
    * OpenCV package
    * PX4 packages such as pymavlink
    * Drone Kit: Enables dronekit.IO for PX4 use case
    * gdb, strace: Adds support for debug tools to aid developers in debug
    * Core build essentials: Adds support for compilers and builds tools on the target device
    * Python essentials: python-pip, python-pyserial, python-json, python-cryptography
    * Enabled librealsense and included examples such as cpp-capture
* Added spidev recipe for Intel Aero IMU SPI device support
* FPGA Firmware: Latest JAM file enables support for Aero RTF Drone
* Enabled Watchdog functionality to trigger platform reset in case of hard hang
* Removed dependency on meta-intel by adding support for multimedia LibVA
* Created Intel Aero machine and kernel support based on genericx86-64 with extra features and modules specific to Intel aero platform
* Boot Configurations: 
    * Grub timeout defaults to 3 seconds
    * Added display and serial console logging. To get UART(S1) console logs, follow [these](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-uarts1) instructions

Fixes:
* Removed multilib from local conf to unblock build compilation issues with meta-ros and meta-uav
* Fixed auto broadcasting of SSID (Access Point Mode) by disabling network manager, unblocking auto start of host-apd at boot

_Download binaries from [Intel Download Center](https://downloadcenter.intel.com/download/26335/Intel-Aero-Platform-for-UAV-installation-files)_

***

## Release Notes for v01.00.01

* Initial Release