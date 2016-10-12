_This page has work around/tips/known issues_

***

### Wi-Fi

* **WIFI SSID is not being broadcasted ? Try below commands:**
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start

_Note: This issue is resolved in release v01.00.02_

### USB ssh
* **Getting disconnected from usb ssh ?**
    * Disable NetworkManager on host machine and re-connect via [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh)

### UART(s1)

* Following hardware re-work is needed if there is a need to connect external device **and** get console logs on UART(s1):

    `unstuff: R8105 and R8107 `

    `stuff: R8106 and R8108`

### Cold Reboot after BIOS/Capsule update:

* Per the [BIOS UPDATE](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#updating-the-bios) procedure, the Intel Aero Compute Board reboots automatically after the completion of the BIOS update process. Currently, a **random** issue is observed where a cold reboot is required after the completion of BIOS udpate process _(Following message 'Finish FOTA Capsule Update Process' indicates completion of BIOS update process)_ on the HDMI display