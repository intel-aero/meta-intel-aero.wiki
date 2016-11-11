_This page contains instructions on WiFi streaming use case._

# WiFi streaming using QGroundControl:
## Pre-requisites:
* A Host PC with WiFi
* Install QGroundControl by following [this link](http://qgroundcontrol.com/downloads/)

_**Note**: It may be possible that video stream is blocked by firewall/VPN. In that case, you may want to disable the firewall/VPN on the host PC_

## Procedure:
* Connect your Host PC to Intel Aero WiFi access point as described in [this link](https://github.com/intel-aero/meta-intel-aero/wiki/Functionality#ap-access-point-mode).
* Verify that the IP address assigned by Intel Aero to your host PC is `192.168.1.2`. If not, then follow these sub-steps (otherwise proceed further):
      * ssh on to Intel Aero (192.168.1.1) using username ‘root’.
      * Open `/etc/init.d/mavlink_bridge.sh` file using vi and look for below line:

                mavlink_bridge.py 192.168.1.2 &
      * Change the IP address 192.168.1.2 in the above line to the IP address that has been assigned to your Host PC.
      * Restart `mavlink_bridge.sh` using below command on Intel Aero console:

                /etc/init.d/mavlink_bridge.sh restart

* Make sure you have disabled any sort of firewall/VPN on your Host PC.
* Launch QGroundControl on Host PC. It will open into the flight path mode. You need to click on the QGC Icon to get at the configuration area as shown below:

   ![](https://github.com/intel-aero/images/blob/master/1.jpg)

* Click on the Comm Links button. This will bring up the Comm Links configuration page. Then click on Add as shown below:

   ![](https://github.com/intel-aero/images/blob/master/2.jpg)

* This will bring up the Create New Link Configuration. Configure the link as shown below:

   ![](https://github.com/intel-aero/images/blob/master/3.jpg)

* You will now see the new comm link in QGroundControl as shown below:

   ![](https://github.com/intel-aero/images/blob/master/4.jpg)

* Then ssh on to Intel Aero (192.168.1.1) using username ‘root’ and launch gstreamer on Intel Aero:

        gst-launch-1.0 v4l2src  device=/dev/video13 do-timestamp=true ! video/x-raw, format=YUY2, width=640, height=480, framerate=15/1 ! autovideoconvert ! vaapih264enc ! rtph264pay !  udpsink host=192.168.1.2 port=5600

 _**Notes**_:

 1.  Usually the IP address assigned by Intel Aero is 192.168.1.2. However, you can verify the IP address assigned to your host PC and change the above command with appropriate IP address.
 2.  Above commands are for VGA (640x480) resolution at 15 FPS. Frame size and Frame rate parameters in the above commands can be configured as required. WiFi streaming has been tested upto HD (1280x720) resolution.

* Once you launch gstreamer command on Intel Aero, go back to flight path mode (as shown in the image below) and you will start seeing video stream from Intel Aero at the bottom left corner in QGroundControl window.

   ![](https://github.com/intel-aero/images/blob/master/5.JPG)

# WiFi streaming using Gstreamer:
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

* Then Putty (ssh) on to Intel Aero (192.168.1.1) using username ‘root’ and launch gstreamer on Intel Aero:

        gst-launch-1.0 v4l2src  device=/dev/video13 do-timestamp=true ! video/x-raw, format=YUY2, width=640, height=480, framerate=30/1 ! autovideoconvert ! vaapih264enc ! rtph264pay !  udpsink host=192.168.1.2 port=5013

  _**Notes**_:

 1.  Usually the IP address assigned by Intel Aero is 192.168.1.2. However, you can verify the IP address assigned to your Windows host by running `ipconfig/all` on command prompt and change the above command with appropriate IP address.
 2.  Above commands are for VGA (640x480) resolution at 30 FPS. Frame size and Frame rate parameters in the above commands can be configured as required. WiFi streaming has been tested upto HD (1280x720) resolution.