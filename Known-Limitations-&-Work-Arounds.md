_This page has work around/tips/known issues_

***

* [UART](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#uart)
* [Wi-Fi SSID](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#wi-fi)
* [Wi-Fi Cold Boot](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#wi-fi-cold-boot-issue)
* [USB ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#usb-ssh)
* [Cold Reboot after BIOS Update](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#cold-reboot-after-bioscapsule-update)
* [No HDMI display](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#no-hdmi-display-during-os-installation)
* [Disbale MavLink](https://github.com/intel-aero/meta-intel-aero/wiki/Known-Limitations-&-Work-Arounds#disable-mavlink-bridge)

***

### UART

This changes the baudrate that communicates between the Flight Controller and the Computer Board to 921600. In order to get a reliable communication there are some changes on the Linux side that's done here and will be part of a new version in future. Without upgrading the distro/packages these are the equivalent instructions:

* Add this line to the `/lib/systemd/system/mavlink-router.service` under `[Service]` section:
`ExecStartPre=/bin/bash -c 'echo 4 > /sys/class/tty/ttyS1/rx_trig_bytes'`
* Change baudrate of the uart port for mavlink-router in `/etc/mavlink-router/main.conf`
* Change baudrate of the update script in `/usr/sbin/aerofc-update.sh`

***

### Wi-Fi SSID

* **WIFI SSID is not being broadcasted ? Try below commands:**
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start

_Note: This issue is resolved in BSP release v01.00.02. For more information follow [BSP Build Components](https://github.com/intel-aero/meta-intel-aero/wiki/Software-Release-Notes#bsp-build-components)_

***
### Wi-Fi Cold-Boot Issue

* **Occasionally during cold boot, network controller fails to enumerate causing WIFI to not work:**
    * Work around for this issue is to issue warm reboot command
    * Issue `reboot` command at the console prompt, to initiate a warm reset to the compute board
    * Run `lspci` command at the console prompt to check if network controller has been enumerated after warm reset

_Note: This issue is resolved in BSP release v01.00.04. For more information follow [BSP Build Components](https://github.com/intel-aero/meta-intel-aero/wiki/Software-Release-Notes#bsp-build-components)_
***
### USB ssh

* **Getting disconnected from usb ssh ?**
    * Disable NetworkManager on host machine and re-connect via [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh)

***
### Cold Reboot after BIOS/Capsule update:

* Per the [BIOS UPDATE](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-bios) procedure, the Intel Aero Compute Board reboots automatically after the completion of the BIOS update process. Currently, a **random** issue is observed where a cold reboot is required after the completion of BIOS update process 
* Following message on HDMI display, indicates completion of BIOS update process 'Finish FOTA Capsule Update Process'

***
### No HDMI display during OS installation:

* Intermittent issue with loss of HDMI display is observed during OS installation. Due to this issue, several attempts may be required to successfully flash the board

***