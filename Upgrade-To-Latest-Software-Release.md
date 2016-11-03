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
* Run below command on console prompt to check BIOS version:

        root@intel-aero:~# dmesg | grep DMI

  Return of version string as shown below confirms that Compute Board is updated with latest official BIOS:

 _`BIOS Aero-01.00.11 10/24/2016`_.

* Run below command on console prompt to check OS version:

        root@intel-aero:~# cat /proc/version

  Return of version string as shown below confirms that Compute Board is updated with latest official OS:

 _`Fri Oct 28 17:58:08 PDT 2016`_.