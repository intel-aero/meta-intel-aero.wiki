_This page contains steps to test hardware media acceleration feature._

# Hardware Pre-requisites:
* [Intel® RealSense™ camera (R200)](http://click.intel.com/intel-realsense-developer-kit-r200.html)
* HDMI Monitor
* Micro HDMI to HDMI cable

# Setup Environment:
* Connect the Intel® RealSense™ camera (R200) to the Intel Aero Compute board.
* Connect Intel Aero Compute Board to HDMI monitor via Micro HDMI to HDMI cable and boot the board.
* On the console prompt, export the Display environment variable:

        export DISPLAY=:0

# Capture, store, and playback:
 * For unlimited stream capture (Press CTRL-C to stop capture) and store:

        gst-launch-1.0 -e v4l2src device=/dev/video13 ! autovideoconvert format=i420 width=1920 height=1080 framerate=30/1 ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=encoded_video.mp4
 * For limited stream capture and store:

        gst-launch-1.0 v4l2src device=/dev/video13 num-buffers=2000 ! autovideoconvert format=i420 width=1920 height=1080 framerate=30/1 ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=encoded_video.mp4

   _Note: num-buffers value can be changed to an appropriate duration for capture._

 * To playback the stored file:

        gst-launch-1.0  filesrc location=encoded_video.mp4 ! qtdemux ! vaapidecode ! fpsdisplaysink

# Encode and playback:
* Download a YUV clip from internet with YUV420 format.
* Copy the file on Intel Aero board.
* Generate H.264 encoded data from YUV clip (Use appropriate video parameters such as Width, Height):

        gst-launch-1.0 filesrc location=<filepath> !  videoparse format=i420 width=1920 height=1080 framerate=30/1 ! vaapih264enc rate-control=cbr tune=high-compression ! qtmux ! filesink location=encoded_video.mp4

* Play the MP4 file on the screen invoking H.264 HW decode:

        gst-launch-1.0 filesrc location=encoded_video.mp4 ! qtdemux ! vaapidecode ! fpsdisplaysink

# WiFi streaming:
## Pre-requisites:
* A Windows Host PC with WiFi
* Install gstreamer on your windows machine by following [this link](https://gstreamer.freedesktop.org/data/pkg/windows/1.10.0/). If your Windows machine is 32 bit, use "gstreamer-1.0-x86-1.10.0.msi" and if your Windows machine is 64-bit, use "gstreamer-1.0-x86_64-1.10.0.1.msi".

_**Note**: It may be possible that video stream is blocked by firewall/VPN. In that case, you may want to disable the firewall/VPN on the host PC_

## Procedure:
* Connect your Windows Host PC to Intel Aero WiFi access point as described in [this link](https://github.com/intel-aero/meta-intel-aero/wiki/Functionality#ap-access-point-mode).
* Make sure you have disabled any sort of firewall/VPN on your Windows Host PC.
* Open command prompt on Windows host PC and:

        cd C:\gstreamer\1.0\x86\bin

  or

      cd C:\gstreamer\1.0\x86_64\bin

* Launch gstreamer on Windows host PC first:

        gst-launch-1.0.exe -e udpsrc port=5013 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, a-framerate=(string)30.000000, a-framesize=(string)640-480" ! rtph264depay ! avdec_h264 ! autovideosink

* Then launch gstreamer on Intel Aero:

        gst-launch-1.0 v4l2src  device=/dev/video13 do-timestamp=true ! video/x-raw, format=YUY2, width=640, height=480, framerate=30/1 ! autovideoconvert ! vaapih264enc ! rtph264pay !  udpsink host=192.168.1.2 port=5013

  _**Notes**_:

 1.  Usually the IP address assigned by Intel Aero is 192.168.1.2. However, you can verify the IP address assigned to your Windows host by running `ipconfig/all` on command prompt and change the above command with appropriate IP address.
 2.  Above commands are for VGA (640x480) resolution at 30 FPS. Frame size and Frame rate parameters in the above commands can be configured as required. WiFi streaming has been tested upto HD (1280x720) resolution.


