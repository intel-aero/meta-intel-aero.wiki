# Choice of OSes

Intel is shipping Intel Aero (RTF Drone and Compute Board) with Yocto linux preinstalled and you should download and flash the updated version of this image ([details here](02-Initial-Setup)) to update the hardware when you receive it. This Yocto build is preconfigured and highly customized for Intel Aero.

In parallel to this Intel supported Yocto image, Intel is providing documentation and packages to let you install Ubuntu yourself, manually. We do NOT provide a prepackaged and customized version of Ubuntu. Compared to Yocto, Ubuntu can be interesting for rapid prototyping and software development.

Yocto for a Ready-To-Fly experience or Ubuntu for prototyping and development, you have the choice.

# Installing Ubuntu on Intel Aero

## Upgrade Yocto first

To keep it simple, [please upgrade to the latest version of Yocto](02-Initial-Setup) and flash the BIOS, FPGA, Flight Controller. Check everything works, then install Ubuntu. It will replace Yocto and keep the BIOS, FPGA and Flight Controller.

## OS

* Download [Ubuntu 16.04.3 x64 Desktop](https://www.ubuntu.com/download/desktop/thank-you?country=US&version=16.04.3&architecture=amd64)
* Create a bootable disk (refer to the Ubuntu documentation)
* Plug Intel Aero to the wall power supply, the USB-OTG adapter, bootable USB key, hub, keyboard and mouse.
Power on
* Type ESC to enter the BIOS
* Select boot manager, select your USB key and press Enter
* Install Ubuntu as you would on a computer

## Intel repository

* Connect Intel Aero to the network with internet access (using Ubuntu's network manager)
* Open a terminal
* Add the Intel Aero repository (and key) to your sources:
```bash
echo 'deb https://download.01.org/aero/deb xenial main' | sudo tee /etc/apt/sources.list.d/intel-aero.list
wget -qO - https://download.01.org/aero/deb/intel-aero-deb.key | sudo apt-key add -
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install aero-system
sudo reboot
```
## Checks
### Kernel version
Check the kernel version with `uname -a`, you should see:
```
Linux frelon 4.4.76-aero-1.2 #1 SMP PREEMPT Mon Nov 6 19:42:57 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
```
  It should have aero in the kernel name.

### Number of video devices
To check if the camera drivers are correctly installed, list the video devices with
```bash
ls /dev/video*
```
You should see a list like `/dev/video0  /dev/video1  /dev/video2 ...` up to 13. If less than 13, it's a problem (If you see only 3 video devices, it means you booted the wrong kernel).

### MAVLink router
Check if the system is listening for MAVLink messages on port 5760 thanks to MAVLink router (for the Ready To Fly Drone only):
```bash
netstat -l|grep 5760
```
you should see:
```
tcp        0      0 *:5760                  *:*                     LISTEN     
```
If not, it's a problem. (You may have booted the wrong kernel, or something else is wrong)

## Additional packages

We propose you install the following packages, as **everything we'll do next depends on them**:
```bash
sudo apt-get install gstreamer-1.0 libgstreamer-plugins-base1.0-dev libgstrtspserver-1.0-dev gstreamer1.0-vaapi gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav ffmpeg v4l-utils
sudo apt-get install openssh-server python-pip
```

## Intel Aero Maintenance tools

### Get Version

```bash
sudo aero-get-version.py
```
will return BIOS, FPGA and OS information, but not yet the Flight Controller version. We'll update the tool very soon.
Airmap is not installed yet, so version not reported is expected. 

### FPGA

Similar to Yocto: `sudo jam -aprogram /etc/fpga/aero-rtf.jam` (`aero-rtf.jam` if you are using the RTF drone, `aero-compute-board.jam` if you are using the board only).

### Flight Controller

That's valid only for the Ready To Fly drone.
```bash
cd /etc/aerofc/px4/
sudo aerofc-update.sh nuttx-aerofc-v1-default.px4
```
For more details, refer to the [02-Initial-Setup#flashing-the-flight-controller-rtf-only](main setup page).

## Intel's Camera Streaming Daemon

We propose you install CSD to stream video with RTSP over the network.
```bash
sudo apt install autoconf automake autogen git libavahi-client-dev libavahi-core-dev libavahi-glib-dev gstreamer-1.0 libgstreamer-plugins-base1.0-dev libgstrtspserver-1.0-dev libtool
git clone https://github.com/01org/camera-streaming-daemon.git
cd camera-streaming-daemon
git submodule update --init --recursive
./autogen.sh c
make
sudo make install
sudo systemctl start csd
sudo systemctl status csd
sudo systemctl enable csd
```
You should see something like:
```bash
csd.service - Camera Streaming Daemon
   Loaded: loaded (/lib/systemd/system/csd.service; disabled; vendor preset: enabled)
   Active: active (running) since Wed 2017-11-08 17:28:00 PST; 6min ago
 Main PID: 14616 (csd)
   CGroup: /system.slice/csd.service
           └─14616 /usr/bin/csd

Nov 08 17:28:00 frelon systemd[1]: Started Camera Streaming Daemon.
Nov 08 17:28:00 frelon csd[14616]: Could not open conf file '/etc/csd/main.conf' (No such file or directory)
Nov 08 17:28:01 frelon csd[14616]: Failed to connect to Mir: Failed to connect to server socket: No such file or directory
Nov 08 17:28:01 frelon csd[14616]: Unable to init server: Could not connect: Connection refused
Nov 08 17:28:01 frelon csd[14616]: (gst-plugin-scanner:14618): Clutter-CRITICAL **: Unable to initialize Clutter: Could not initialize 
Nov 08 17:28:01 frelon csd[14616]: (gst-plugin-scanner:14618): Clutter-Gst-CRITICAL **: Unable to initialize Clutter
Nov 08 17:28:02 frelon csd[14616]: AVAHI START
```
If you check the port 8554 with `netstat -l|grep 8554`, it's listening:
```bash
tcp        0      0 *:8554                  *:*                     LISTEN
```
We have started CSD without configuring it manually: it will find the video devices automatically and propose feeds. As a test, use VLC on your computer and open the video2 feed `rtsp://192.168.1.4:8554/video2`. On my network, Intel Aero has IP 192.168.1.4 but yours will be different of course (type `ifconfig wlp1s0` to see your IP).
![VLC RTSP](/intel-aero/Documents/raw/master/doc_photos/vlc_rtsp.png)
