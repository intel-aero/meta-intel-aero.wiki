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

Here's an example with e-con systems [See3Cam USB3 camera](https://www.e-consystems.com/UltraHD-USB-Camera.asp).
It is not an Intel recommended/supported hardware. We just provide the documentation as a typical example.
* plug the camera on the USB3 with the USB3-OTG cable (sold by Intel as an accessory).
* run ``lsusb``:
```
Bus 002 Device 002: ID 8086:0a80 Intel Corp. 
Bus 002 Device 003: ID 2560:c1d0  
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
There's a new line (2nd line) corresponding to the camera, showing it's correctly connected as a USB device.
* run ``dmesg``:
```
...
[ 2580.288919] usb 2-1: new SuperSpeed USB device number 3 using xhci_hcd
[ 2580.302449] usb 2-1: LPM exit latency is zeroed, disabling LPM.
[ 2580.305441] uvcvideo: Found UVC 1.00 device See3CAM_CU130 (2560:c1d0)
[ 2580.307009] uvcvideo 2-1:1.0: Entity type for entity Extension 3 was not initialized!
[ 2580.307023] uvcvideo 2-1:1.0: Entity type for entity Processing 2 was not initialized!
[ 2580.307032] uvcvideo 2-1:1.0: Entity type for entity Camera 1 was not initialized!
[ 2580.307580] input: See3CAM_CU130 as /devices/pci0000:00/0000:00:14.0/usb2/2-1/2-1:1.0/input/input5
[ 2580.310773] hid-generic 0003:2560:C1D0.0001: hiddev0: USB HID v1.11 Device [e-con systems See3CAM_CU130] on usb-0000:00:14.0-1/input2
```
The camera is recognized as a UVC device, as expected (and as a HID device, too).
* run ``ls /dev/video*`` to list the video devices:
```
/dev/video0  /dev/video1  /dev/video2  /dev/video3
```
Before connecting the camera, we could see video0,1,2 corresponding to the Intel RealSense R200 camera (depth and RGB sensors). We now have a new video device video3.
It means this camera can be used as a video device, should you want to.
* to capture a frame from the /dev/video3 device:
```
gst-launch-1.0 v4l2src device=/dev/video3 num-buffers=1 ! jpegenc ! filesink location="test.jpg"
```
* a 13Mpixels, 2.4Mo jpg file is created, here are the ``identify test.jpg`` results:
```
test.jpg JPEG 4224x3156 4224x3156+0+0 8-bit sRGB 2.398MB 0.000u 0:00.000
```

