_This page has work around/tips_
* Run below commands, if SSID is not being broadcasted
    * killall NetworkManager
    * /etc/rc1.d/K20autostart-hostapd.sh stop
    * /etc/rc1.d/K20autostart-hostapd.sh start