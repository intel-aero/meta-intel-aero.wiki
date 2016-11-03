***
_This page contains instructions on how to upgrade to official release_
***

## Upgrade to official release:
* Download pre-built images from [Intel Download Center](https://downloadcenter.intel.com/download/26389/UAV-installation-files-for-Intel-Aero-Platform?v=t)
* [Update BIOS](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-bios)
* [Prepare USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#prepare-usb-installer)
* [Flash OS](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#flash-intel-aero-image) on Intel Aero Compute Board
* [Update FPGA Firmware](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-fpga-firmware)

## Verify Aero is running upgraded official release:
* Run below command on console prompt to verify BIOS version:

        root@intel-aero:~# dmesg | grep DMI

  You are running latest official BIOS if output of above command contains string:

 _`BIOS Aero-01.00.11 10/24/2016`_.

* Run below command on console prompt to verify OS version:

        root@intel-aero:~# cat /proc/version

  You are running latest official OS if output of above command contains string:

 _`Fri Oct 28 17:58:08 PDT 2016`_.