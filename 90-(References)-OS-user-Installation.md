# Choice of OSes

Intel is shipping Intel Aero (RTF Drone and Compute Board) with Yocto linux preinstalled and you should download and flash the updated version of this image ([details here](02-Initial-Setup)) to update the hardware when you receive it. This Yocto build is preconfigured and highly customized for Intel Aero.

In parallel to this Intel supported Yocto image, Intel is providing documentation and packages to let you install Ubuntu yourself, manually. We do NOT provide a prepackaged and customized version of Ubuntu. Compared to Yocto, Ubuntu can be interesting for rapid prototyping and software development.

Yocto for a Ready-To-Fly experience or Ubuntu for prototyping and development, you have the choice.

# Installing Ubuntu on Intel Aero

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
```
echo 'deb https://download.01.org/aero/deb xenial main' | sudo tee /etc/apt/sources.list.d/intel-aero.list
wget -qO - https://download.01.org/aero/deb/intel-aero-deb.key | sudo apt-key add -
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install aero-system
sudo reboot
```
* To check if the drives are correctly installed, list the video devices with
```
ls /dev/video*
```
You should see a list like `/dev/video0  /dev/video1  /dev/video2`. We currently propose drivers for the Intel RealSense R200 camera only.

## Additional packages

We propose you install the following packages, as we'll use them in the other pages:
```
sudo apt-get install install gstreamer-1.0 libgstreamer-plugins-base1.0-dev libgstrtspserver-1.0-dev gstreamer1.0-vaapi gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav
sudo apt-get install openssh-server
```


