## One Time Pre-requisites 
* Ubuntu 14.04.4 LTS (Recommended) development machine
* Tools required to compile: git, C++ Compiler (g++), makeinfo (or texinfo), gawk, chrpath

## Intel Aero Development Environment Setup:
Follow Introduction to Yocto Development [Environment](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html) to setup development machine

## Yocto for Intel Aero

### Get sources

To get Yocto **krogoth** branch run the following commands

    git clone -b krogoth http://git.yoctoproject.org/git/poky
    cd poky; export POKYSRC=`pwd`

Add open embedded support by getting _meta-openembedded_ layer

    git clone -b krogoth git://git.openembedded.org/meta-openembedded

Add meta-intel support by getting _meta-intel_ layer

    git clone git://git.yoctoproject.org/meta-intel

Add Intel Aero support by getting _meta-intel-aero_ layer

    git clone -b krogoth https://github.com/intel-aero/meta-intel-aero

Add Intel Aero Connectivity support by getting _meta-intel-aero-connectivity_ layer

    git clone -b krogoth https://github.com/intel-aero/meta-intel-aero-connectivity


### Set environment

Initialize build environment variables

    source oe-init-build-env

Add below layers by adding absolute path to _conf/bblayers.conf_

    BBLAYERS += "${TOPDIR}/../meta-intel"
    BBLAYERS += "${TOPDIR}/../meta-intel-aero"
    BBLAYERS += "${TOPDIR}/../meta-intel-aero-connectivity"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-oe"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-python"
    BBLAYERS += "${TOPDIR}/../meta-openembedded/meta-networking"

Copy meta-intel-bsp _conf/local.conf_

    cp $POKYSRC/meta-intel-aero/conf/local.conf conf/local.conf

### Build Intel Aero Image

    bitbake intel-aero-image

### Prepare USB installer
_**WARNING: Please verify which is the path of the block device you want to modify (Replace sdX accordingly). Otherwise you can destroy your build system's hard disk!!**_

    sudo dd if=tmp/deploy/images/genericx86_64/intel-aero-image-genericx86-64.iso of=/dev/sdX bs=1M

### Flash Intel Aero Image
Hardware Pre-requisites:
* USB Hub
* USB drive with ISO image - Follow above 'Prepare USB installer' procedure 
* USB OTG Cable
* HDMI Monitor
* Micro HDMI to HDMI cable
* USB Keyboard
* USB Mouse (optional)

Procedure:
* Plug in USB installer & keyboard to the USB hub.
* Connect micro B end of USB OTG cable to USB 3.0 OTG port of the board. Connect the other end to the USB hub.
* Connect power adapter and power on the Intel Aero board. Press ‘Escape’ key when you see 'Intel Aero Platform for UAVs' splash screen to enter the BIOS setup screen.
* Scroll down to “Boot Manager” and press Enter.
* In the following screen, under “EFI Boot Devices”, select 'EFI USB Device'.
* In the following “GRUB” menu, select ‘Install’ option to install the Image onto eMMC.
* Follow the console prompt to install image on the eMMC.
* Console will prompt the user to remove the USB installer and press enter. This will reboot the system. On the next boot Intel Aero will boot Linux yocto from the eMMC.



