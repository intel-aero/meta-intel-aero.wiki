_This page has work around/tips/known issues_

***

### Wi-Fi

* **WIFI SSID is not being broadcasted ? Try below commands:**
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start

_Note: This issue is resolved in release v01.00.02_

***
### USB ssh

* **Getting disconnected from usb ssh ?**
    * Disable NetworkManager on host machine and re-connect via [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh)

***
### Cold Reboot after BIOS/Capsule update:

* Per the [BIOS UPDATE](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-bios) procedure, the Intel Aero Compute Board reboots automatically after the completion of the BIOS update process. Currently, a **random** issue is observed where a cold reboot is required after the completion of BIOS udpate process _(Following message 'Finish FOTA Capsule Update Process' indicates completion of BIOS update process)_ on the HDMI display

***
### No HDMI display during OS installation:

* Intermittent issue with loss of HDMI display is observed during OS installation. Due to this issue, several attempts may be required to successfully flash the board.