_This page provides more information on how to enable more functionality on Intel-Aero Board_
# Wi-Fi

## AP (Access Point) Mode:
* **Connect to the Intel-Aero board (Access Point Mode)**
    * By default at boot, device behaves as an access point. It provides SSID CR_AP-MAC.
    * Scan the network for SSID: CR_AP-MAC, from the endpoint device.
    * Use WPA2 PSK: 1234567890 to connect to Intel-Aero
    * Use following command to test the connection: ping 192.168.1.2
    * Response expected from above command:

        `PING 192.168.0.2 (192.168.0.2): 56 data bytes`

        `64 bytes from 192.168.0.2: seq=0 ttl=64 time=5.652 ms`

        `64 bytes from 192.168.0.2: seq=1 ttl=64 time=2.962 ms`

        `64 bytes from 192.168.0.2: seq=2 ttl=64 time=4.811 ms`

        `64 bytes from 192.168.0.2: seq=3 ttl=64 time=3.064 ms`

        `64 bytes from 192.168.0.2: seq=4 ttl=64 time=3.750 ms`

## Station Mode:
* **Connect to the Intel-Aero board (Station Mode)**
    * At boot Intel-Aero behaves as a access point (by default). To switch to station mode use command "./etc/init.d/autostart-supplicant.sh start"
    * SSID 'CR_AP-MAC' will no more be broadcasted and now device is able to scan and connect itself to access points that are available and visible to the board. By default, you will automatically be connected to an open network, if one is available.
    * You also can connect to a secured Access Point using, below commands:
        * Run command: wpa_cli –iwlan0 --> This opens an interactive shell to perform below stesps
            * scan --> Scan for accessible networks 
            * scan_res --> Show results for scan
            * add_net --> it should return a number, here it is considered to return 1. Use appropriate number for below commands
            * set_net 1 ssid 'AP SSID' --> sets the SSID to desired access point
            * set_net 1 psk 'AP PSK' --> sets the password to desired access point
            * enable_net 1
            * select_net 1 --> wait for several minutes to be connected
            * save_config --> config will be saved to /etc/wpa_supplicant.conf so that next time board will be connected automatically. _(but beware that it overwrites /etc/wpa_supplicant.conf)_
        * quit

    * _Note: To switch back to AP mode use command "./etc/init.d/autostart-hostapd.sh start"_