# [Hardware](#hardware)
## Power
If you use the wall socket power adapter, connect the cable as described in [the first page](https://github.com/guermonprez/IntelAero1/wiki/01-About-Intel-Aero#wall-socket-power-adapter).
If you use a LiPo battery, refer to the manual of your charger and battery to safely charge your LiPo battery. Then connect the battery to Intel Aero XT60 connector.

A long press of the power button should switch on Intel aero. You'll ear a bip and see light coming from the arm LEDs.

## Connecting cables
Connect:
* OTG USB cable to aero
* USB hub to OTG cable
* keyboard, mouse and boot key to the hub (see next chapter on how to build this key)
* micro HDMI cable to aero

![USB-OTG and microHDMI connected](/intel-aero/Documents/raw/master/doc_photos/cables_usb-hdmi-connected_small.jpg)

[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/cables_usb-hdmi-connected.jpg)

## Plugging / Unplugging the fan
* If you use the Intel Compute Board, there is a passive heat-sink and no fan. It is ok as long as you don't run complex codes that would cause Aero to heat and require a fan. If you do, we recommend you install a temporary fan (ex: USB powered fan) during development.
* If you use the Intel Aero Ready to Fly kit, a fan is included. If you plan to leave the drone on your desk all day and do not plan to run complex codes that would cause the board to heat, unplugging the fan may be an option. To do so, unscrew the top screws, slightly open the lid and unplug the fan connector.

# [Flashing](#flashing)
## Different parts of the drone to flash
Intel Aero Compute Board is like your laptop or server: it has an UEFI BIOS and an operating system.
Both will need to be flashed.

But the Compute Board also has a FPGA, in charge of routing the IOs between the processor (SoC, System-on-Chip to be precise) and the motors plus flight controller. In certain cases, the FPGA will need to be flashed too.

If you have the Intel Aero Ready To Fly kit, you have the Intel Aero Flight Controller in it. You may have to flash it in certain cases (if you do PX4 development or want to change some FC settings).

To summarize:
1. .rpm for the BIOS (the rpm is in fact just unpacking the UEFI file to the /boot partition, the BIOS will upgrade itself from there).
2. .iso files for the linux operating system
3. .jam for the FPGA, in certain cases
4. .px4 for the Flight Controller, in certain cases

[downloadcenter.intel.com page to download the UEFI and linux image](https://downloadcenter.intel.com/download/26389/UAV-installation-files-for-Intel-Aero-Platform?v=t)

Important note: After downloading files, always check the md5 hash of the file matches the md5 published on Intel's download website. Do not flash if the hashes do not match.

On linux, open a terminal, go to the right folder and type:
```shell
md5sum intel-aero-image-intel-aero.iso
```
![md5sum on linux](/intel-aero/Documents/raw/master/doc_photos/install_01_md5sum_linux.png)

On windows, open [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) and check the "md5 hash" option:
![md5sum on windows](/intel-aero/Documents/raw/master/doc_photos/install_01_md5_windows.png)


___________ where are the jam and px4 ? __________

## Choice of operating system images
As explained in the [About Intel Aero](01-About-Intel-Aero#os-and-sw-development-methods), Intel is providing a Yocto filesystem image and supporting it.

You may also want to build your own Yocto filesystem image, as Yocto Project is designed to help you build your own customized image. Be aware that this process may take hours of compilation and more than 50Gb of disk.

The community may provide some documentations on how to install Ubuntu 16.04 on Aero using a bootable USB key, but it is not supported by Intel.

In all cases, you will end up with an *.iso file. You will then flash it on a USB key and boot Intel Aero from this key.

## Flashing the BIOS
* Format a USB key with Fat32 and put the .rpm file on it
* Insert the USB key in the USB hub connected to Intel Aero
* Using a keyboard and HDMI screen on Aero, mount the USB key by typing:
  ```shell
  root@intel-aero:~# mkdir /temp
  root@intel-aero:~# mount -t vfat /dev/sda1 /temp
  root@intel-aero:~# rpm -ivh /temp/capsule*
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
  get_aero_version.py
  ```
  You should see a message like:
  ```shell
  BIOS_VERSION = Aero-01.00.12_Prod
  OS_VERSION = v01.00.04
  AIRMAP_VERSION = 1.8
  FPGA_VERSION = unknown
  ```

## Creating a usb key to flash the Operating System
On Windows:
* Download and install [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
* Insert the removable/USB disk to the windows machine (it will be formated)
* Launch Win32 Disk Imager and select the iso file under Image file. The tool is looking for *.img files, and our image is an *.iso file. So change the extension filter, bottom right of the window.
![win32 disk imager](/intel-aero/Documents/raw/master/doc_photos/install_02_flash_windows_filter.png)
* Select the appropriate device to write to from the dropdown menu
* Click 'write' to write raw disk image to USB disk and wait to finish
![win32 disk imager](/intel-aero/Documents/raw/master/doc_photos/install_01_md5_windows.png)

On Ubuntu:
* Insert the removable/USB disk to the linux machine
* In a terminal, type:
  ```shell
  sudo dd if=Downloads/intel-aero-image-intel-aero.iso of=/dev/sdX bs=1k
  ```
  Where X is the letter of your USB key (be careful not to format the USB key and not your main disk !). It may take a few minutes.

## Flash Intel Aero operating system

* As with the BIOS update, use a keyboard and screen
* Just after powering on the board, type ESC to enter the BIOS menu
![BIOS](/intel-aero/Documents/raw/master/doc_photos/install_bios_bootmanager.jpg)

* Boot from USB
![BIOS](/intel-aero/Documents/raw/master/doc_photos/install_bios_usb.jpg)

* Select install
![GRUB](/intel-aero/Documents/raw/master/doc_photos/install_yocto_grub.jpg)

* You may have to press Y+enter twice during the installation process to confirm you want to overwrite the Intel Aero disk (called eMMC).
![FLASH](/intel-aero/Documents/raw/master/doc_photos/install_yocto_question.jpg)

* End of flashing, proposing to remove the USB key and reboot
![End](/intel-aero/Documents/raw/master/doc_photos/install_yocto_end.jpg)

* After reboot, you should see a terminal, fullscreen
![Terminal](/intel-aero/Documents/raw/master/doc_photos/install_yocto_terminal.jpg)

* Check the OS version:
  ```shell
  get_aero_version.py
  ```
  You should see a message like:
  ```shell
  BIOS_VERSION = Aero-01.00.12_Prod
  OS_VERSION = v01.00.04
  AIRMAP_VERSION = 1.8
  FPGA_VERSION = unknown
  ```

## Flash intel aero flight controller
__________ TODO

## Flash fpga
__________ TODO

# [Connection](#connection)
## Connect with ssh over Wifi AP for Intel's Yocto build
By default, Intel's Yocto for Aero is broadcasting a WiFi access point called 'Aero-<MAC>'. You can now remove the screen-keyboard from Aero and do the next steps over ssh from your laptop.

Connect your laptop to the wifi and ssh to the IP 192.168.1.1 (on Windows, use putty ssh client).

If you have installed Ubuntu, the Wifi card should have been recognized correctly and you'll have to connect Aero to your Wifi network.

## Change to Wifi client to have internet access for Intel's Yocto build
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

## Alternative: Connect with ssh over USB
Most users will prefer the keyboard-screen method, or the ssh-wifi method.

But it is also possible to use a USB cable between Aero and your PC.
Aero will be seen as a USB device from your PC and a new network interface will appear.
By configuring this interface with a static IP, you'll be able to ssh to Aero over USB.

Example from a linux workstation (a USB network interface called "enp0s20u5" appeared after plugging the USB cable): 
```shell
sudo ifconfig enp0s20u5 192.168.7.1
ssh root@192.168.7.2
```
You will be connected as root on "intel-aero".

Note: as you are connected to aero network interface on top of your regular internet access, your PC may have problems accessing both networks in parallel (if you use Ubuntu on your workstation, disabling network manager will solve this problem). That is why the Wifi method is the preferred method.



