### Wi-Fi
_This page has work around/tips/known issues_
* **WIFI SSID is not being broadcasted ? Try below commands:**
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start

### USB ssh
* **Getting disconnected from usb ssh ?**
    * Disable NetworkManager on host machine and re-connect via [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh)