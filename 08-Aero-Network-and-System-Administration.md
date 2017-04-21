# [SysAdmin: Ubuntu Installation](#sysadmin-ubuntu-installation)
Ubuntu is not supported by Intel on Aero. We are providing a Yocto based image.

But you can install it yourself. You can expect an easy installation (boot, wifi, video, storage, USB OTG work).

As you will likely want to use RealSense cameras (ROS, SLAM, collision avoidance, ... ?), please note:
* librealsense requires kernel patches. The library is currently supporting Ubuntu 16.04 with kernel 4.4.0. Do not install a newer 16.04.02 and stick to Ubuntu 16.04 original image. Please refer to their [official installation page on Ubuntu](https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md)
* To plug an external RealSense camera like the ZR300 or R200, you will need to use a USB3 OTG cable. Not all OTG cables are the same. We successfully tested the "ACON 638528-001 rev 1.0".
* RealSense cameras require power. We recommend you use a powered hub.
* _The RealSense camera of the RTF Drone is currently not supported_.

After you have everything installed, you should see the video devices in /dev/video*

# [Networking: Access Point Wifi](#networking-access-point-wifi)
By default, Intel's Yocto for Aero is broadcasting a WiFi access point called 'Aero-<MAC>' and **Wi-Fi password is 1234567890**.

The IP of Aero is 192.168.8.1 (newer releases) or 192.168.1.1 (older releases). Login is root, no password.

Launch a terminal and connect to aero via ssh.
```bash
ssh root@192.168.8.1
# or ssh root@192.168.1.1 for older releases
```

On Linux it's possible to use the link-local name rather than fixed IP. Refer to the documentaiton of your
distro on how to enable it; it's enabled by default on Fedora and [Archlinux's documentation](https://wiki.archlinux.org/index.php/avahi#Hostname_resolution)
work on several distros:

```bash
ssh root@intel-aero.local
```

# [Networking: Internet Access](#networking-internet-access)
In order to have internet access on Aero board it's possible to switch it to client mode so it connects to your Access Point instead of being an Access Point itself.

To change the wifi configuration, connect locally to Aero (with keybaord and screen, or direct USB cable).

* To switch to Wifi client mode use the command:
  ```shell
  /etc/init.d/autostart-supplicant.sh start
  ```
* Open the command line Wifi tool:
  ```shell
  wpa_cli –iwlan0
  ```
* Scan Wifi networks, show results, add a network config, select it, set the password, enable and select it, save:
  ```shell 
  scan
  scan_res
  add_net
  # will return a number, ex: 1
  set_net 1 ssid "my_ssid"
  # note : if your network has spaces, use the mac adress instead
  set_net 1 bssid "xx:xx:xx:xx:xx:xx"
  set_net 1 psk "my_password"
  enable_net 1
  select_net 1
  save_config
  # it will write the config in /etc/wpa_supplicant.conf
  quit
  ifconfig wlan0
  ```
  The result of ifconfig will give your IP address. Or you can ask your router-dhcp server what IP was assignated to Intel Aero.

* With this method, your PC and Aero both have internet access and you can ssh to Aero.
  The SSID and password are saved in a file between reboots. But the board will reboot with the AP mode by default.
  To set the client mode as default after future reboots, type:
  ```shell
  update-rc.d -f autostart-hostapd.sh remove
  update-rc.d -f autostart-supplicant.sh defaults
  reboot
  ```

* If you want to switch back to AP mode by default at boot type:
  ```shell
  update-rc.d -f autostart-supplicant.sh remove
  update-rc.d -f autostart-hostapd.sh defaults
  reboot
  ```
