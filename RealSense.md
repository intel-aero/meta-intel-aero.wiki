_This page contains examples on how to use RealSense (R200) Camera._

# Hardware Pre-requisites:
* [Intel® RealSense™ camera (R200)](http://click.intel.com/intel-realsense-developer-kit-r200.html)
* HDMI Monitor
* Micro HDMI to HDMI cable

# Setup Environment:
* Connect the Intel® RealSense™ camera (R200) to the Intel Aero Compute board.
* Connect Intel Aero Compute Board to HDMI monitor via Micro HDMI to HDMI cable and boot the board.
* On the console prompt, export the Display environment variable:

        export DISPLAY=:0

# RealSense Examples:
* Intel Aero SW comes with librealsense sample examples located at `/usr/share/librealsense/examples/`.
* These examples can be invoked as follows:

        /usr/share/librealsense/examples/cpp-capture

* Alternatively, you can use gst-launch-1.0 application for RealSense R200 camera preview as shown below. 

# Camera preview:
* ## RealSense R200 RGB Camera:
    * For Full-HD preview:

            gst-launch-1.0 v4l2src device=/dev/video13 ! xvimagesink
    * For VGA preview

            gst-launch-1.0 v4l2src device=/dev/video13 ! video/x-raw,width=640,height=480,framerate=30/1  ! xvimagesink

* ## RealSense R200 Depth Camera:
        gst-launch-1.0 v4l2src device=/dev/video11 ! xvimagesink


# Hardware Acceleration with RealSense R200 Camera:
To use hardware acceleration, please follow [this link](https://github.com/intel-aero/meta-intel-aero/wiki/Hardware-Media-Acceleration).
