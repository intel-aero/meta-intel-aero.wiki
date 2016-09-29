_This page has work around/tips/known issues_
* **WIFI SSID is not being broadcasted ? Try below commands:**
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start

* **Connect to the Intel-Aero board (Access Point Mode)**
    * By default at boot, device behaves as an access point. It provides SSID CR_AP-MAC.
    * Scan the network for SSID: CR_AP-MAC, from the endpoint device.
    * Use WPA2 PSK: 1234567890 to connect to Intel-Aero
    * Use following command to test the connection: ping 192.168.1.2

* **Connect to the Intel-Aero board (Station Mode)**
    * At boot Intel-Aero behaves as a access point (by default). To switch to station mode use command "./etc/init.d/autostart-supplicant.sh start"
    * SSID 'CR_AP-MAC' will no more be broadcasted and now device is able to scan and connect itself to access points that are available and visible to the board. By default, you will automatically be connected to an open network, if one is available.
    * You also can connect to a secured Access Point using, below commands:
        * scan_res -> scan for available access point
        * add_net --> it should return a number, here it is considered to return 1. Use appropriate number for below commands
        * set_net 1 ssid 'AP SSID' --> sets the SSID to desired access point
        * set_net 1 psk 'AP PSK' --> sets the password to desired access point
        * enable_net 1
        * select_net 1 --> wait for several minutes to be connected
        * save_config --> config will be saved to /etc/wpa_supplicant.conf so that next time board will be connected automatically.
        * quit

*** Getting disconnected from usb ssh ?**
    * Disable NetworkManager on host machine and re-connect via [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh)



