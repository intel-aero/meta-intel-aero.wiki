_This page contains examples on how to use RealSense (R200) Camera._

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
