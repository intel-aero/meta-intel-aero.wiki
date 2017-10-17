# Intel RealSense R200

## Hardware Pre-requisites:
* [Intel® RealSense™ camera (R200)](http://click.intel.com/intel-realsense-developer-kit-r200.html)
* HDMI Monitor
* Micro HDMI to HDMI cable

## Setup Environment:
* Connect the Intel® RealSense™ camera (R200) to the Intel Aero Compute board.
* Connect Intel Aero Compute Board to HDMI monitor via Micro HDMI to HDMI cable and boot the board.
* On the console prompt, export the Display environment variable:

        export DISPLAY=:0

## RealSense Examples:
* Intel Aero SW comes with librealsense sample examples located at `/usr/share/librealsense/examples/`.
* These examples can be invoked as follows:

        /usr/share/librealsense/examples/cpp-capture

* Alternatively, you can use gst-launch-1.0 application for RealSense R200 camera preview as shown below. 

## Camera preview:
* RealSense R200 RGB Camera:
    * For Full-HD preview:

            gst-launch-1.0 v4l2src device=/dev/video13 ! xvimagesink
    * For VGA preview

            gst-launch-1.0 v4l2src device=/dev/video13 ! video/x-raw,width=640,height=480,framerate=30/1  ! xvimagesink

* RealSense R200 Depth Camera:
        gst-launch-1.0 v4l2src device=/dev/video11 ! xvimagesink


## Hardware Acceleration with RealSense R200 Camera:
To use hardware acceleration, please follow [this link](https://github.com/intel-aero/meta-intel-aero/wiki/Hardware-Media-Acceleration).

# Third party USB cameras

To plug another camera, you have to consider the type of IO and the drivers.
* We have lots of possible ports, including. SPI, CAN, USB2 or USB3.
* Intel Aero is linux based (yocto as factory install or Ubuntu 16.04.3 as manual installation), you should target cameras with drivers for this selection of linux distributions. Typically it means UVC, USB Video Class.

Here's an example with e-con systems See3Cam USB3 camera.
* plug the camera on the USB3 with the USB3-OTG cable (sold by Intel as an accessory).
* run ``lsusb``:
```
Bus 002 Device 002: ID 8086:0a80 Intel Corp. 
Bus 002 Device 003: ID 2560:c1d0  
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
