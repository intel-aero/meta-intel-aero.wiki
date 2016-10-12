_This page contains software release notes for Intel Aero Compute Board BSP_


***
## Release Notes for v01.00.02

* Features added:
    * AirMap SDK
    * OpenCV package
    * PX4 packages such as pymavlink
* Tools or packages added:
    * Drone Kit: Enables dronekit.io for PX4 use case
    * gdb, strace: Adds support for debug tools to aid developers in debug
    * Core build essentials: Adds support for compilers and builds tools on the target device
    * Python essentials: python-pip, python-pyserial, python-json, python-cryptography
* Enabled kernel driver for Atom ISP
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
* Added support in Atom ISP to enable hardware flip in vertical/horizontal direction before an image is captured or previewed
* Fixed auto broadcasting of SSID (Access Point Mode) by disabling network manager, unblocking auto start of host-apd at boot

_Download binaries from [Intel Download Center](https://downloadcenter.intel.com/download/26335/Intel-Aero-Platform-for-UAV-installation-files)_

***

## Release Notes for v01.00.01

* Initial Release