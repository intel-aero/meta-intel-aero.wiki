# [Video streaming](#video-streaming)
## [Video streaming using QGroundControl](video-streaming-using-qgroundcontrol)
If you're using the Yocto build provided by Intel (v1.6 or newer), the Camera Streaming Daemon is already installed. If you're using Ubuntu, it's a [manual installation](). This daemon will stream the video feeds over the network with RTSP. It cover the RGB sensor of Intel RealSense, but also the bland and white downward facing camera, the depth and Infrared sensors.

Procedure:
* Following the calibration procedure, you should have QGroundControl already installed and connected to Intel Aero.
* Make sure you have disabled any sort of firewall/VPN on your Host PC.
* Launch QGroundControl on Host PC. It will open into the flight path mode. You need to click on the QGC Icon to see the configuration and scroll down:

   ![](https://raw.githubusercontent.com/intel-aero/Documents/master/doc_photos/qgc_rtsp.png)

* Video settings: RTSP
* URL: rtsp://192.168.8.1:8554/video13

* Go back to the flight view. The bottom left view should show the video.

   ![](https://raw.githubusercontent.com/intel-aero/Documents/master/doc_photos/qgc_rtsp_video.png)

_**Note**: It may be possible that video stream is blocked by firewall/VPN. In that case, you may want to disable the firewall/VPN on the host PC_

## [Video streaming using Gstreamer](#video-streaming-using-qgroundcontrol)

Intel Aero is proposing 5 RTSP video feeds:
* RealSense R200, HD camera: rtsp://192.168.8.1:8554/video13
* RealSense R200, depth sensor: rtsp://192.168.8.1:8554/rsdepth
* RealSense R200, infrared first camera: rtsp://192.168.8.1:8554/rsir
* RealSense R200, infrared second camera: rtsp://192.168.8.1:8554/rsir2
* Bottom facing black and white global shutter: rtsp://192.168.8.1:8554/bottom

You can access the RTSP feeds from QGroundControl or any compatible video player.
If you have a linux PC, try gstreamer with the latency=0 setting:
```bash
gst-launch-1.0 rtspsrc location=rtsp://192.168.8.1:8554/bottom latency=0 ! decodebin ! autovideosink
```

_**Note**: It may be possible that video stream is blocked by firewall/VPN. In that case, you may want to disable the firewall/VPN on the host PC_

## [Video streaming using VLC](#video-streaming-using-vlc)
You can use VLC:
```bash
vlc rtsp://192.168.8.1:8554/video13
```
_**Note**: It may be possible that video stream is blocked by firewall/VPN. In that case, you may want to disable the firewall/VPN on the host PC_

# Intel RealSense R200 (Ubuntu)

## Why RealSense?
The Intel RealSense R200 camera is included in the Intel Aero Ready-To-Fly drone. If you're working with the Intel Aero Compute Board, it is part of the Intel Aero Vision Accessory Kit.

The R200 will give you depth, infrared and RGB information. You can use it as a regular webcam (RGB) first to keep it simple and deal with depth data later.

## Linux setup
In this documentation, we're working with Ubuntu 16.04.3, as [installed on this page](90-(References)-Ubuntu).
You should see the camera as a video device when you run ``ls /dev/video*``:
```
/dev/video0  /dev/video1  /dev/video2
```
A single R200 camera has 3 feeds. The first two are for depth, the third for RGB.

## Take a RGB photo
gstreamer is a great tool to work with video devices:
```
gst-launch-1.0 v4l2src device=/dev/video2 num-buffers=1 ! jpegenc ! filesink location="rs.jpg"
```
## Record video
let's use vaapih264enc to take advantage of the hardware accelerated video encoding (Ctrl-C to stop):
```
gst-launch-1.0 -e v4l2src device=/dev/video2 ! autovideoconvert format=i420 width=1920 height=1080 framerate=30/1 ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=encoded_video.mp4
```
and limit the recording to 3000 frames:
```
 gst-launch-1.0 v4l2src device=/dev/video2 num-buffers=2000 ! autovideoconvert format=i420 width=1920 height=1080 framerate=30/1 ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=encoded_video.mp4
```


## Control the camera settings
We'll use the standard V4L2 tools. Install with ``apt install v4l-utils`` and run ``v4l2-ctl --list-devices`` :
```
Intel RealSense 3D Camera R200 (usb-0000:00:14.0-4):
	/dev/video0
	/dev/video1
	/dev/video2
```

List possible controls with ``v4l2-ctl --list-ctrls -d /dev/video2``:
```
                     brightness (int)    : min=0 max=255 step=1 default=56 value=56
                       contrast (int)    : min=16 max=64 step=1 default=32 value=32
                     saturation (int)    : min=0 max=255 step=1 default=128 value=128
                            hue (int)    : min=-2200 max=2200 step=1 default=0 value=0
 white_balance_temperature_auto (bool)   : default=1 value=1
                          gamma (int)    : min=100 max=280 step=1 default=220 value=220
                           gain (int)    : min=0 max=256 step=1 default=32 value=32
           power_line_frequency (menu)   : min=0 max=2 default=0 value=0
      white_balance_temperature (int)    : min=2000 max=8000 step=1 default=6500 value=6500 flags=inactive
                      sharpness (int)    : min=0 max=7 step=1 default=0 value=0
         backlight_compensation (int)    : min=0 max=4 step=1 default=1 value=1
                  exposure_auto (menu)   : min=0 max=3 default=3 value=3
              exposure_absolute (int)    : min=1 max=666 step=1 default=1 value=1 flags=inactive
```
And change one, as a test:
```
v4l2-ctl -d /dev/video2 -c brightness=56
```

## Graphical tools
### gstreamer
If you are connected to Intel Aero graphically, with a HDMI cable, you can run a graphical tool.
The simplest tool is gstreamer:
```
gst-launch-1.0 v4l2src device=/dev/video2 ! xvimagesink
```
You can play around with the settings, like changing to VGA, 30fps:
```
gst-launch-1.0 v4l2src device=/dev/video13 ! video/x-raw,width=640,height=480,framerate=30/1  ! xvimagesink
```

### guvcview
For a more user friendly tool, install guvcview with ```apt install guvcview```.

# Network Video Streaming

You have the video device available on linux, it's up to you to process and store or send the video over the network using the tool of your choice. A typical choice is to use gstreamer as it is very versatile and standard. A nicer tool is proposed by Intel's open source Camera Streaming Daemon. We'll cover both.

In the following examples, my drone has the IP 192.168.1.4 and my laptop 192.168.1.147.

## Network streaming with gstreamer
First, install the required gstreamer encoder with ``apt install gstreamer1.0-vaapi``.

Then, on Aero, launch a gstreamer command to get video from the RGB sensor of the R200 camera (/dev/video2), select a VGA resolution at 15fps, use the hardware accelerated h264 encoder and send it to my laptop's IP.
```
gst-launch-1.0 v4l2src  device=/dev/video2 do-timestamp=true ! video/x-raw, format=YUY2, width=640, height=480, framerate=15/1 ! autovideoconvert ! vaapih264enc ! rtph264pay !  udpsink host=192.168.1.147 port=5600
```
On my laptop

# Third party USB cameras

## Camera choice
To plug another camera, you have to consider the type of IO and the drivers.
* We have lots of possible ports, including. SPI, CAN, USB2 or USB3.
* Intel Aero is linux based (yocto as factory install or Ubuntu 16.04.3 as manual installation), you should target cameras with drivers for this selection of linux distributions. Typically it means UVC, USB Video Class.
Note: most action cameras do NOT have linux drivers publicly available.

## Connecting and first camera shot
Here's an example with e-con systems [See3Cam USB3 camera](https://www.e-consystems.com/UltraHD-USB-Camera.asp).
It is not an Intel recommended/supported hardware. We just provide the documentation as a typical example of linux camera integration.

Plug the camera on the USB3 with the USB3-OTG cable (sold by Intel as an accessory).

Note: we're working with Ubuntu 16.04.3 in this example.

Run ``lsusb``:
```
Bus 002 Device 002: ID 8086:0a80 Intel Corp. 
Bus 002 Device 003: ID 2560:c1d0  
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
There's a new line (2nd line) corresponding to the camera, showing it's correctly connected as a USB device.

Run ``dmesg``:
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

Run ``ls /dev/video*`` to list the video devices:
```
/dev/video0  /dev/video1  /dev/video2  /dev/video3
```
Before connecting the camera, we could see video0,1,2 corresponding to the Intel RealSense R200 camera (depth and RGB sensors). We now have a new video device video3.
It means this camera can be used as a video device, should you want to.

To capture a frame from the /dev/video3 device, you could use a variety of methods, but gstreamer is incredibly versatile:
```
gst-launch-1.0 v4l2src device=/dev/video3 num-buffers=1 ! jpegenc ! filesink location="test.jpg"
```

A 13Mpixels, 2.4Mo jpg file is created, here are the ``identify test.jpg`` results:
```
test.jpg JPEG 4224x3156 4224x3156+0+0 8-bit sRGB 2.398MB 0.000u 0:00.000
```
The quality of the photo may not be optimal, as we have not played with the camera settings yet.

## Camera settings, graphical tool
To launch a graphical tool, make sure you're connected to the graphical console (HDMI cable).
A typical graphical tool to control the UVC setting is guvcview (install with ``apt install guvcview``).
It's convenient to play around with your camera settings and find a good set of camera parameters.

## Camera settings, command line
To control the settings from command line, install V4L2 tools with ``apt install v4l-utils`` and list the devices with ``v4l2-ctl --list-devices``:
```
See3CAM_CU130 (usb-0000:00:14.0-1):
	/dev/video3
Intel RealSense 3D Camera R200 (usb-0000:00:14.0-4):
	/dev/video0
	/dev/video1
	/dev/video2
```

List possible controls with ``v4l2-ctl --list-ctrls -d /dev/video3``:
```
                     brightness (int)    : min=-15 max=15 step=1 default=0 value=0
                       contrast (int)    : min=0 max=30 step=1 default=10 value=10
                     saturation (int)    : min=0 max=60 step=1 default=16 value=16
 white_balance_temperature_auto (bool)   : default=1 value=1
                          gamma (int)    : min=40 max=500 step=1 default=220 value=220
                           gain (int)    : min=0 max=100 step=1 default=0 value=0
      white_balance_temperature (int)    : min=1000 max=10000 step=50 default=5000 value=5000 flags=inactive
                      sharpness (int)    : min=0 max=127 step=1 default=16 value=16
                  exposure_auto (menu)   : min=0 max=3 default=1 value=0
              exposure_absolute (int)    : min=1 max=10000 step=1 default=156 value=312 flags=inactive
                   pan_absolute (int)    : min=-648000 max=648000 step=3600 default=0 value=0
                  tilt_absolute (int)    : min=-648000 max=648000 step=3600 default=0 value=0
                  zoom_absolute (int)    : min=100 max=800 step=1 default=100 value=100
```
And change one, as a test:
```
v4l2-ctl -d /dev/video2 -c brightness=56
```


