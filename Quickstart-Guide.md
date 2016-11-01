
_Quick start to setup development machine, get source code, build, flash and setup hardware etc._

***

## One Time Pre-requisites 
* Ubuntu 14.04.4 LTS (Recommended) development machine
* Tools required to compile: git, C++ Compiler (g++), makeinfo (or texinfo), gawk, chrpath

***

## Intel Aero Development Environment Setup:
Follow Introduction to Yocto Development [Environment](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html) to setup development machine

***
## Yocto for Intel Aero

### Get sources

To get Yocto **krogoth** branch run the following commands

    git clone -b krogoth http://git.yoctoproject.org/git/poky
    cd poky; export POKYSRC=`pwd`
    cd meta-yocto-bsp; git checkout e93596fe74927e2e2f4dd7f671994ccb9744cff8; cd $POKYSRC

Add open embedded support by getting _meta-openembedded_ layer

    git clone -b krogoth git://git.openembedded.org/meta-openembedded
    cd meta-openembedded; git checkout 851a064b53dca3b14dd33eaaaca9573b1a36bf0e; cd $POKYSRC

Add Intel Aero support by getting _meta-intel-aero_ layer

    git clone https://github.com/intel-aero/meta-intel-aero
    cd meta-intel-aero;git checkout -b krogoth v01.00.02;cd $POKYSRC

Add Intel Aero Connectivity support by getting _meta-intel-aero-connectivity_ layer

    git clone https://github.com/intel-aero/meta-intel-aero-connectivity
    cd meta-intel-aero-connectivity; git checkout -b krogoth v01.00.02;cd $POKYSRC

Add meta-uav support by getting _meta-uav_ layer

    git clone https://github.com/intel-aero/meta-uav.git
    cd meta-uav; git checkout v01.00.02; cd $POKYSRC

Add meta-qt4 support by getting _meta-qt4_ layer

    git clone git://git.yoctoproject.org/meta-qt4.git
    cd meta-qt4; git checkout fc9b050569e94b5176bed28b69ef28514e4e4553; cd $POKYSRC

Add meta-qt5 support by getting _meta-qt5_ layer

    git clone git://github.com/meta-qt5/meta-qt5.git
    cd meta-qt5; git checkout 9aa870eecf6dc7a87678393bd55b97e21033ab48; cd $POKYSRC

Add meta-intel-aero-librealsense support by getting _meta-intel-aero-librealsense_ layer

    git clone https://github.com/intel-aero/meta-intel-aero-librealsense.git
    cd meta-intel-aero-librealsense; git checkout v01.00.02; cd $POKYSRC

***

### Set environment

Initialize build environment variables

    source oe-init-build-env

Add below layers by adding absolute path to _conf/bblayers.conf_

    BBLAYERS += "${TOPDIR}/../meta-qt4"
    BBLAYERS += "${TOPDIR}/../meta-qt5"
    BBLAYERS += "${TOPDIR}/../meta-uav"
    BBLAYERS += "${TOPDIR}/../meta-intel-aero"
    BBLAYERS += "${TOPDIR}/../meta-intel-aero-connectivity"
    BBLAYERS += "${TOPDIR}/../meta-intel-aero-librealsense"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-oe"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-python"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-networking"

Copy meta-intel-aero _conf/local.conf_

    cp $POKYSRC/meta-intel-aero/conf/local.conf conf/local.conf

### Build Intel Aero Image

    bitbake intel-aero-image

***

### Prepare USB installer

Download latest ISO from [Intel Download Center](https://downloadcenter.intel.com/download/26335/Intel-Aero-Platform-for-UAV-installation-files) and before you proceed, ensure md5sum of downloaded ISO is same as listed on the Download Center .If md5sum differs, then DO NOT proceed to next step, as it may brick your board. Try downloading the images again or [build your own image](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#get-sources) or contact us to [get help](https://communities.intel.com/community/tech/intel-aero)

**For Linux**:

_**WARNING: Please verify which is the path of the block device you want to modify (Replace sdX accordingly). Otherwise you can destroy your build system's hard disk!!**_

    sudo dd if=tmp/deploy/images/intel-aero/intel-aero-image-intel-aero.iso of=/dev/sdX bs=1M

**For Windows**:
Use an application to write a iso image to a removable device, for example Win32 Disk Imager

_**WARNING: Please verify which is the device you want to use. Otherwise you can overwrite a different storage device!!**_

* [Download Win32 Disk Imager-from sourceforge.net](https://sourceforge.net/projects/win32diskimager/files/latest/download) and install it
* Insert the removable/USB disk to the windows machine
* Launch the Win32 Disk Imager application and select the iso file under Image file
* Select the appropriate device to write to from the dropdown menu
* Select 'write' to write raw disk image to USB disk and wait to finish

***

### Flash Intel Aero Image
**Hardware Prerequisites**:
* USB Hub (Self powered)
* USB drive with ISO image - Follow above [Prepare USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#prepare-usb-installer-linux) procedure 
* Micro USB male to USB A female OTG Cable
* HDMI Monitor
* Micro HDMI to HDMI cable
* USB Keyboard
* USB Mouse (optional)

**Procedure to flash the iso to eMMC:**
* Plug in USB installer & keyboard to the USB hub. Please make sure USB hub is powered
* Connect micro B end of USB OTG cable to USB 3.0 OTG port of the board. Connect the other end to the USB hub
* Connect power adapter and power on the Intel Aero board. Press ‘Escape’ key when you see 'Intel Aero Platform for UAVs' splash screen to enter the BIOS setup screen
* Scroll down to “Boot Manager” and press Enter
* In the following screen, under “EFI Boot Devices”, select 'EFI USB Device'
* In the following “GRUB” menu, select ‘Install’ option to install the Image onto eMMC
* Follow the console prompt to install image on the eMMC
* Console will prompt the user to remove the USB installer and press enter. This will reboot the system. On the next boot Intel Aero will boot Linux yocto from the eMMC

**Procedure to boot from USB installer:**
* Plug in USB installer & keyboard to the USB hub. Please make sure USB hub is powered
* Connect micro B end of USB OTG cable to USB 3.0 OTG port of the board. Connect the other end to the USB hub
* Connect power adapter and power on the Intel Aero board. Press ‘Escape’ key when you see 'Intel Aero Platform for UAVs' splash screen to enter the BIOS setup screen
* Scroll down to “Boot Manager” and press Enter
* In the following screen, under “EFI Boot Devices”, select 'EFI USB Device'
* In the following “GRUB” menu, select ‘boot’ option to boot the Image from USB installer
* Intel Aero will boot Linux yocto from the USB installer

***

## Log into Intel Aero:
* via HDMI: The platform will enter shell directly without need for any credentials
* via UART:

    `user: root`

    `password: <press enter>`

***

## How to get to a console:
There are three ways to get to the console of Intel Aero compute board:
### via HDMI:
**Hardware Prerequisites**:
* USB Hub (Self powered)
* USB 3.0 Micro-B male to USB Type-A female Cable, provided with Intel Aero Compute Board
* HDMI Monitor
* Micro HDMI to HDMI cable
* USB Keyboard
* USB Mouse (optional)

**Procedure**:
* Connect micro HDMI end of cable to the Intel Aero Compute Board and other end of the cable to HDMI monitor
* Connect USB3.0 Micro-B end of the cable to USB 3.0 OTG port of the board. Connect the other end of the cable to the USB hub or USB Keyboard. If you use USB Hub (make sure USB hub is powered), you can connect multiple devices to the Intel Aero board such as USB mouse, USB flash drive, etc
* Connect the wall power adapter to power-on the Intel Aero board. At the GRUB menu, press enter to boot (OS will boot if no response is received within 3 seconds)
* Intel Aero Compute Board will boot to console prompt on the HDMI monitor. If this is first boot, it may take up to 60 seconds.

### via ssh:
**Hardware Prerequisite**:
* Micro-B to standard A USB cable.

**Procedure**:
* Connect USB Micro-B end of the cable to USB 3.0 OTG port of the Intel Aero Compute Board. Connect the other end to your Linux host machine
* Connect the wall power adapter to power-on the Intel Aero Compute Board
* Ensure networking is disabled on the host (avoids auto-managing of usb0 interface)
* On Linux host, run below command to assign IP address to usb0 interface:

    ``sudo ifconfig usb0 192.168.7.1``

* Intel Aero IP for usb0 interface is 192.168.7.2. Run below command to ssh into Intel Aero Compute Board from Linux host machine:

    ``ssh root@192.168.7.2``

### via UART(S1):
**Hardware Prerequisite**:
* USB to TTL serial cable

**Procedure**:
* Following is the pin configuration of UART(s1) located on the power connector cable: Black is ground, Blue is TX and Yellow is RX. Connect the USB-TTL serial cable to your host and other end of cable(i.e TTL) to UART breakout with correct mapping of GND,TX and RX.
* Boot to console and edit /etc/inittab file
* Replace line 's0:12345:respawn:/bin/start_getty 115200 ttyS0' with 's1:12345:respawn:/bin/start_getty 115200 ttyS1'
* Save the file and reboot the board
* The console logs will now be routed via UART(s1). Keep in mind, with this change the UART(s1) is being used for console logs and cannot be used to connect or communicate with other external devices such as flight controller etc

***

## Updating the BIOS
BIOS Firmware updates to the Intel-Aero Board, called “capsules” are distributed as “rpm” packages. The procedure to update the BIOS is given below.

**Prerequisites**:
* The Intel Aero Compute Board should already have a firmware flashed in it
* OS is provisioned and boots to shell

**Flash Capsule**:
* Download latest capsule/BIOS from [Intel Download Center](https://downloadcenter.intel.com/download/26335/Intel-Aero-Platform-for-UAV-installation-files) and before you proceed, ensure md5sum of downloaded capsule is same as listed on Download Center . If md5sum differs, then DO NOT proceed to next step, as it may brick your board. Try downloading the capsule again or contact us to [get help](https://communities.intel.com/community/tech/intel-aero)
* Push the capsule to your system using ssh or a flash drive. When using a flash drive, it is assumed that the it has a known partition file system (i.e. vfat) and that the "rpm" file has been copied into the root folder of the flash drive. The USB flash drive has to be connected to the Intel Aero Compute Board through a hub and pushed in as follows:_

  ```
  root@intel-aero:~# mkdir temp
  root@intel-aero:~# mount -t vfat /dev/sda1 ~/temp
  ```

* Install rpm:

    ```
    root@intel-aero:~# rpm -ivh <capsule-file>
    ```
    Below message indicates rpm being successfully installed in /boot/
    ```
    Preparing...                  ################################################# [100%]
        1. capsule                ################################################# [100%]

    Double check installation by confirming BIOSUPDATE.fv is located in /boot/
    ```

    In case capsule is already installed, it can be removed with below command
    ```
    root@intel-aero:~# rpm -e <capsule_version>
    ```


* Reboot the Intel Aero Compute Board and you should see the BIOS update messages as below on the HDMI screen followed by an automatic reboot with the udpated BIOS. 

  ```
  GoTo FOTA Process Begin.
  Back up BIOS for seamless recovery. File size is: 0x3C9000
  CHTT_X64_RELEASE_RECOVERY.ROM written onto eMMC. Continue to update Firmware.
  Set FOTA Process Step:  21
  Start to update firmware 
  Updating firmware… <n%> Completed.
  Flash Update Complete Status Success. Ready to reset…
  Set FOTA Process Step:  FF
  AFU: Delete File CHTT_X64_RELEASE_RECOVERY.ROM on eMMC.
  AFU: Delete File BIOSUpdate.FV on eMMC.
  Finish FOTA Capsule Update Process.
```

**CAUTION**: 
* **DO NOT** remove power from the Intel Aero board Compute Board during capsule update process. The BIOS might get corrupted and the Compute Board may not boot again. [ Read this](https://github.com/intel-aero/meta-intel-aero/wiki/Debug-and-Recovery#below-symptoms-indicate-that-the-platform-is-bricked-in-other-words-does-not-boot) to confirm if the board is bricked. In this situation, please contact Intel via [this forum](https://communities.intel.com/community/tech/intel-aero ).
***