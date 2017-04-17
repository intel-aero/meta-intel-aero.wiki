# [Hardware](#hardware)
## Power
If you use the wall socket power adapter, connect the cable as described in [the first page](https://github.com/guermonprez/IntelAero1/wiki/01-About-Intel-Aero#wall-socket-power-adapter).
If you use a LiPo battery, refer to the manual of your charger and battery to safely charge your LiPo battery. Then connect the battery to Intel Aero XT60 connector.

A short press of the power button should switch on Intel aero. You'll hear a bip and see light coming from the arm LEDs.

## Connecting cables
You have the choice between 2 options:
* connect a USB key only and flash the system
* connect a USB key, hub, keyboard, mouse and HDMI screen to flash the system and have full local graphical login

Choice 1: Connect a USB key only
* OTG USB cable to aero (you can reuse an old USB2 OTG cable, but if you're buying a new one pick a USB3)
* USB key to OTG USB cable

Choice 2: Connect all devices
* OTG USB cable to aero (you can reuse an old USB2 OTG cable, but if you're buying a new one pick a USB3)
* USB hub to OTG cable (optional, only needed if keyboard and USB thumb drive are used at the same time)
* keyboard, mouse and USB thumb drive (see next chapter on how to build this key)
* micro HDMI cable to aero


![USB-OTG and microHDMI connected](/intel-aero/Documents/raw/master/doc_photos/cables_usb-hdmi-connected_small.jpg)

[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/cables_usb-hdmi-connected.jpg)

## Plugging / Unplugging the fan
* If you use the Intel Compute Board, there is a passive heat-sink and no fan. It is ok as long as you don't run complex code that would cause Aero to heat and require a fan. If you do, we recommend you install a temporary fan (ex: USB powered fan) during development.
* If you use the Intel Aero Ready to Fly kit, a fan is included. If you plan to leave the drone on your desk all day and do not plan to run complex codes that would cause the board to heat, unplugging the fan may be an option. To do so, unscrew the top screws, slightly open the lid and unplug the fan connector.

# [Flashing](#flashing)
## Different parts of the drone to flash
Intel Aero Compute Board is like your laptop or server: it has an UEFI BIOS and an operating system.
Both will need to be flashed.

But the Compute Board also has a FPGA, in charge of routing the IOs between the processor (SoC, System-on-Chip to be precise) and the motors plus flight controller. In certain cases, the FPGA will need to be flashed too.

If you have the Intel Aero Ready To Fly kit, you also have the Intel Aero Flight Controller in it. You may have to flash it in certain cases (if you do flight controller development or want to change some FC settings). Flashing the FC means you'll have to go though the QGroundControl sensor calibrating procedure. (By default Intel is proposing and supporting px4 on Aero Flight Controller, but [ArduPilot.org](http://ardupilot.org/copter/docs/common-intel-aero-rtf.html) has documented the flashing procedure for ArduPilot).

To summarize:
1. .rpm for the BIOS (the rpm is in fact just unpacking the UEFI-BIOS file to the /boot partition, it will upgrade itself from there).
2. .iso files for the Linux operating system
3. .jam for the FPGA, in certain cases
4. .px4 for the Flight Controller, in certain cases

Where to get the files:
* [downloadcenter.intel.com page to download the .rpm UEFI-BIOS file and .iso linux image](https://downloadcenter.intel.com/download/26389/UAV-installation-files-for-Intel-Aero-Platform?v=t).
* .jam and .px4 are part of the .iso
Important note: After downloading files, always check the md5 hash of the file matches the md5 published on Intel's download website. Do not flash if the hashes do not match.

On linux, open a terminal, go to the right folder and type:
```shell
md5sum intel-aero-image-intel-aero.iso
```
![md5sum on linux](/intel-aero/Documents/raw/master/doc_photos/install_01_md5sum_linux.png)

On windows, open [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) and check the "md5 hash" option:

![md5sum on windows](/intel-aero/Documents/raw/master/doc_photos/install_01_md5_windows.png)


## Flashing the BIOS
* Get an empty USB thumb drive, format it as FAT32 from your workstation and copy the rpm file you got from the [download center](https://downloadcenter.intel.com/download/26389/UAV-installation-files-for-Intel-Aero-Platform?v=t) on it.
* Plug it on aero and type the following commands for the installation:
  ```shell
  root@intel-aero:~# mount /dev/sda1 /mnt # we mount the drive
  root@intel-aero:~# rpm -ivh /mnt/capsule*.rpm # install rpm
  root@intel-aero:~# reboot
  ```
  It will copy some files to the /boot directory.
* Reboot, the UEFI BIOS will detect the files and update. You should see:
  ```
  GoTo FOTA Process Begin.
  Back up BIOS for seamless recovery. File size is: 0x3C9000
  CHTT_X64_RELEASE_RECOVERY.ROM written onto eMMC. Continue to update Firmware.
  Set FOTA Process Step:  21
  Start to update firmware 
  Updating firmware… <n%> Completed.
  Flash Update Complete Status Success. Ready to reset…
  Set FOTA Process Step:  FF
  AFU: Delete File CHTT_X64_RELEASE_RECOVERY.ROM on eMMC.
  AFU: Delete File BIOSUpdate.FV on eMMC.
  Finish FOTA Capsule Update Process.
  ```
* Check the BIOS version:
  ```shell
  aero-get-version.py
  ```
  You should see a message like:
  ```shell
  BIOS_VERSION = Aero-01.00.12_Prod
  OS_VERSION = v1.2
  AIRMAP_VERSION = 1.8
  FPGA_VERSION = 0xc0
  ```

## Flashing Intel Aero Linux Distribution

### Create an USB drive to flash the Operating System
Easy method: For Linux, Windows and MacOS you can use [Etcher](https://etcher.io/).
* Insert the removable/USB disk to the windows machine (it will be formated)
* Launch Etcher
* Select the .iso file, the USB drive and click on the "Flash" button
* Wait for the image to be written and verified

Alternate method: There are other tools available for specific operating systems, if it's preferred. Windows users can use [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) and Linux/MacOS users can use the following command in the terminal:

  ```shell
  sudo dd if=/path/to/your/image/intel-aero-image-intel-aero.iso of=/dev/sdX bs=1M
  ```

Where X is the letter of your USB key (be careful not to format the USB key and not your main disk !). It may take a few minutes.

### Connect with ssh over Wi-fi AP
By default, Intel's Yocto for Aero is broadcasting a WiFi access point called 'Aero-<MAC>' and **Wi-Fi password is 1234567890**.

The IP of Aero is 192.168.8.1 (newer releases) or 192.168.1.1 (older releases). Login is root, no password.

Launch a terminal and connect to aero via ssh. Example:
```bash
ssh root@192.168.8.1
# or ssh root@192.168.1.1 for older releases
```

### Flash Intel Aero Linux distribution

Connect the USB drive to Intel Aero using the OTG cable.

If you already have a system with firmware v1.2 or more recent, type the command:
```bash
aero-update-reboot.py
```
If this command does not work, it means you have an older version. Type:
```bash
mkdir -p /tmp/{iso,newroot}
mount -o ro /dev/sda1 /tmp/iso
mount -o loop,ro /tmp/iso/rootfs.img /tmp/newroot
/tmp/newroot/usr/sbin/aero-reboot-update.py
```
The commands above will verify you have a valid USB drive connected, do some sanity checks and reboot into the update image.

Here's how to follow the flash progress:
* If you have a HDMI screen connected to aero, you will see the progress on screen.
* If you have the Aero Compute Board, the RGB LED on the board will blink and change color.
* If you have the Aero RTF Drone, the blue LEDs next to the power button to convey feedback about the update progress. The RGB LED may be difficult to see on the RTF since it's inside the case. You can look to the hole through each the FAN cable is passing in order to check the color of the RGB LED.
![RGB Led on RTF](https://github.com/intel-aero/Documents/raw/master/doc_photos/rgb-led-rtf.png)

LED colors and frequencies:
1. By default the LED is green
1. Before rebooting the RGB LED will become yellow: this means the board started the reboot progress. It takes ~20 seconds. If the BIOS was not updated yet, the reboot command may get stuck. You can remove power and power it on again.
1. When board is rebooted the RGB LED becomes green again.
1. During the update process the RGB LED and the LEDs next to the power button (on RTF) will blink slowly at 1Hz. The time taken by the update process may vary, but should take around 3 minutes.
1. When finished the LEDs will blink fast at 10Hz for 5 seconds and reboot. After that the update process is done and you should be greeted with the new version.

## Flashing the FPGA

Aero comes with 3 FPGA firmwares that can be used, all of them under the `/etc/fpga/` directory.

* `aero-rtf.jam`: this is for use with RTF
* `aero-rtf-recovery.jam`: this is for use with the RTF under special circunstances: it allows Aero to instruct the flight controller to stop on bootloader so we can flash new versions of the firmware even if the firmware stops responding due to a bad update
* `aero-compute-board.jam`: this should be selected if using only the compute board. Note that the labels that accompany the compute board have no meaning. Check the official documentation for each pin.

Flash the new FPGA firmware:
```bash
jam -aprogram /etc/fpga/<firmware>.jam
```

In which `<firmware>` is one of the firmwares above.

## Flashing the Flight Controller (RTF only)

Intel Aero RTF is supported by PX4 and ArduPilot. On the current release there's the recommended version for PX4. The firmwares are located on `/etc/px4-fw/` directory. To update the flight controller use the following command:

```bash
aerofc-update.sh nuttx-aerofc-v1-default.px4
```

You can also flash a new version of the firmware directly from the [PX4 repository](https://github.com/PX4/Firmware/). Follow the instructions on their [wiki](https://dev.px4.io/hardware-intel-aero.html) for that.

Instructions for flashing ArduPilot are going to be provided soon.

After updating the flight stack, make sure to go through the calibration procedures as detailed on [QGroundControl](/meta-intel-aero/wiki/03-First-flight#qgroundcontrol)

## Change to Wifi client to have internet access
In order to have internet access on Aero board it's possible to switch it to client mode so it connects to an Access Point instead of being an Access Point itself.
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


