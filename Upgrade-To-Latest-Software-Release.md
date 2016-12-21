***
_This page contains instructions on how to upgrade to official release_
***

## Upgrade to official release:
* Download pre-built images from [Intel Download Center](https://downloadcenter.intel.com/download/26389/UAV-installation-files-for-Intel-Aero-Platform?v=t)
* [Update BIOS](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-bios) - Check if BIOS update is needed based on [latest official release](https://github.com/intel-aero/meta-intel-aero/wiki/Upgrade-To-Latest-Software-Release#bios)
* [Prepare USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#prepare-usb-installer)
* [Flash OS](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#flash-intel-aero-image) on Intel Aero Compute Board
* [Update FPGA Firmware](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-fpga-firmware)
* [Update PX4 Firmware](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-dronecode-px4-firmware-for-the-intel-aero-ready-to-fly-drone)

## Verify Latest Release Version:

***
###**For Release 01.00.04 and up, use following command:**

        root@intel-aero:~# get_aero_version.py

  Below string confirms that Compute Board is updated with latest official BSP:

        BIOS_VERSION = Aero-01.00.12_Prod

        OS_VERSION = v01.00.04

        AIRMAP_VERSION = 1.8

        FPGA_VERSION = unknown

***
### For releases prior to v01.00.04, use below commands
### BIOS:
* Run below command on console prompt to check current BIOS version:

        root@intel-aero:~# dmesg | grep DMI

  Below string confirms that Compute Board is updated with latest official BIOS:

 _`BIOS Aero-01.00.11 10/24/2016`_.

***

### OS:
* Run below command on console prompt to check current OS version:

        root@intel-aero:~# cat /proc/version

  Below string confirms that Compute Board is updated with latest official OS:

 _`Fri Oct 28 17:58:08 PDT 2016`_.


***