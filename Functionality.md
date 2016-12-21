_This page provides more information on how to enable more functionality on Intel-Aero Board_
# Wi-Fi

## AP (Access Point) Mode:
* **Connect to the Intel-Aero board (Access Point Mode)**
    * By default at boot, device behaves as an access point. It provides SSID Aero-\<MAC>.
    * Scan the network for SSID: Aero-\<MAC>, from the endpoint device.
    * Use WPA2 PSK: 1234567890 to connect to Intel-Aero
    * Use following command on endpoint device to test the connection: ping 192.168.1.1
    * Response expected from above command:

        `PING 192.168.1.1 (192.168.1.1): 56 data bytes`

        `64 bytes from 192.168.1.1: seq=0 ttl=64 time=5.652 ms`

        `64 bytes from 192.168.1.1: seq=1 ttl=64 time=2.962 ms`

        `64 bytes from 192.168.1.1: seq=2 ttl=64 time=4.811 ms`

        `64 bytes from 192.168.1.1: seq=3 ttl=64 time=3.064 ms`

        `64 bytes from 192.168.1.1: seq=4 ttl=64 time=3.750 ms`

**_Note: For releases prior to v01.00.04 the SSID will be 'CR_AP-\<MAC>' instead of 'Aero-\<MAC>'_**

## Station Mode:
* **Connect to the Intel-Aero board (Station Mode)**
    * At boot Intel-Aero behaves as a access point (by default). To switch to station mode use command:

        `./etc/init.d/autostart-supplicant.sh start`

    * SSID 'Aero-\<MAC>' will no more be broadcasted and now device is able to scan and connect itself to access points that are available and visible to the board. By default, you will automatically be connected to an open network, if one is available.
    * You also can connect to a secured Access Point using, below commands:
        * Run command: wpa_cli –iwlan0 --> This opens an interactive shell to perform below steps
            * scan --> Scan for all available networks or request new BSS scan
            * scan_res --> get latest scan results
            * add_net --> add a network. This command returns a number i.e. network ID
            * set_net \<network ID> ssid "AP SSID" --> sets the SSID to desired access point 
                * _NOTE: If there are spaces in SSID, use BSSID instead: set_net \<network ID> bssid "BSSID"_. Format for BSSID is "xx:xx:xx:xx:xx:xx", which is MAC address for wireless access point
            * set_net \<network ID> psk "AP PSK" --> sets the password to desired access point
            * enable_net \<network ID> --> enable the selected network
            * select_net \<network ID> --> select a network and connect. This also disables other networks
            * save_config --> save the current configuration to /etc/wpa_supplicant.conf _(Beware: it overwrites /etc/wpa_supplicant.conf)_
        * For detailed list of available wpa_cli commands run: help 
        * For help on specific available wpa_cli commands run: help \<command name>, _for example: help scan_res_
        * quit --> exit wpa_cli

    * _Note: To switch back to AP mode use command "./etc/init.d/autostart-hostapd.sh start"_

***

## Prerequisites To Connect External Flight Controller(FC):

***
###

1. [Update](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#connect-compute-board-to-external-flight-controller) FPGA firmware to enable communication between HSUART and FC

2. Disable MAVLINK Router:

* Run below command (at every reboot) to disable MAVLINK Router to free up HSUART

    ``root@intel-aero:~# /etc/init.d/mavlink_routerd.sh stop``

* OR permanently disable MAVLINK Router by deleting following files:

    `/etc/rc[1-5].d/S71mavlink_routerd`

`Note: HSUART can be accessed at node /dev/ttyS1`

***
