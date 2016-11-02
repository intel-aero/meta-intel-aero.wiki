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

# Camera preview:
* ## RGB Camera:
    * For Full-HD preview:

            gst-launch-1.0 v4l2src device=/dev/video13 ! xvimagesink
    * For VGA preview

            gst-launch-1.0 v4l2src device=/dev/video13 ! video/x-raw,width=640,height=480,framerate=30/1  ! xvimagesink

* ## Depth Camera:
        gst-launch-1.0 v4l2src device=/dev/video11 ! xvimagesink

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

