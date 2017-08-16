# Quickstart

Note: this information is outdated and here for reference only.

_Quick start to setup development machine, get source code, build, flash and setup hardware etc._

***

## One Time Pre-requisites 
* Ubuntu 14.04.4 LTS (Recommended) development machine
* Tools required to compile: git, C++ Compiler (g++), makeinfo (or texinfo), gawk, chrpath:

        sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm

* Install repo

        curl http://commondatastorage.googleapis.com/git-repo-downloads/repo
        chmod a+x repo
        sudo mv repo /usr/bin/

* For detailed Intel Aero Development Environment setup see below section

***

## Intel Aero Development Environment Setup
Follow Introduction to Yocto Development [Environment](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html) to setup development machine

***
## Yocto for Intel Aero

### Get sources

```bash
mkdir intel_aero; cd intel_aero;
```

To fetch the source code matching a specific release, run:
```
repo init -u https://github.com/intel-aero/intel-aero-manifest.git -m v1.5.1.xml -b master
```

To fetch a the version currently under development, run:

```bash
repo init -u https://github.com/intel-aero/intel-aero-manifest.git -m default.xml -b master
```

With the repository initialized, run the command that actually fetches the code:

```
repo sync -j4
```

***
### Set environment

Initialize build environment variables

    cd poky
    export TEMPLATECONF=../meta-intel-aero/conf/
    source oe-init-build-env

***
### Build Intel Aero Image

With the [environment properly initialized](#set-environment), run:

    bitbake intel-aero-image

***

### Prepare USB installer

Download latest ISO from [Intel Download Center](https://downloadcenter.intel.com/download/26500/UAV-installation-files-for-Intel-Aero-Platform) and before you proceed, ensure md5sum of downloaded ISO is same as listed on the Download Center .If md5sum differs, then DO NOT proceed to next step, as it may brick your board. Try downloading the images again or [build your own image](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#get-sources) or contact us to [get help](https://communities.intel.com/community/tech/intel-aero)

**For Linux**:

_**WARNING: Please verify which is the path of the block device you want to modify (Replace sdX accordingly). Otherwise you can destroy your build system's hard disk!!**_

    sudo dd if=tmp/deploy/images/intel-aero/intel-aero-image-intel-aero.iso of=/dev/sdX bs=1M

**For Windows**:
Use an application to write a iso image to a removable device, for example Win32 Disk Imager

_**WARNING: Please verify which is the device you want to use. Otherwise you can overwrite a different storage device!!**_

* [Download Win32 Disk Imager-from sourceforge.net](https://sourceforge.net/projects/win32diskimager/files/latest/download) and install it
* Insert the removable/USB disk to the windows machine
* Launch the Win32 Disk Imager application and select the iso file under Image file
* Select the appropriate device to write to from the dropdown menu
* Select 'write' to write raw disk image to USB disk and wait to finish

***

### Flash Intel Aero Image
**Hardware Prerequisites**:
* USB Hub (Self powered)
* USB drive with ISO image - Follow above [Prepare USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#prepare-usb-installer-linux) procedure 
* Micro USB male to USB A female OTG Cable
* HDMI Monitor
* Micro HDMI to HDMI cable
* USB Keyboard
* USB Mouse (optional)

**Procedure to flash the iso to eMMC:**
* Plug in USB installer & keyboard to the USB hub. Please make sure USB hub is powered
* Connect micro B end of USB OTG cable to USB 3.0 OTG port of the board. Connect the other end to the USB hub
* Connect power adapter and power on the Intel Aero board. Press ‘Escape’ key when you see 'Intel Aero Platform for UAVs' splash screen to enter the BIOS setup screen
* Scroll down to “Boot Manager” and press Enter
* In the following screen, under “EFI Boot Devices”, select 'EFI USB Device'
* In the following “GRUB” menu, select ‘Install’ option to install the Image onto eMMC
* Follow the console prompt to install image on the eMMC
* Console will prompt the user to remove the USB installer and press enter. This will reboot the system. On the next boot Intel Aero will boot Linux yocto from the eMMC

**Procedure to boot from USB installer:**
* Plug in USB installer & keyboard to the USB hub. Please make sure USB hub is powered
* Connect micro B end of USB OTG cable to USB 3.0 OTG port of the board. Connect the other end to the USB hub
* Connect power adapter and power on the Intel Aero board. Press ‘Escape’ key when you see 'Intel Aero Platform for UAVs' splash screen to enter the BIOS setup screen
* Scroll down to “Boot Manager” and press Enter
* In the following screen, under “EFI Boot Devices”, select 'EFI USB Device'
* In the following “GRUB” menu, select ‘boot’ option to boot the Image from USB installer
* Intel Aero will boot Linux yocto from the USB installer

***

## Log into Intel Aero:
* via HDMI: The platform will enter shell directly without need for any credentials

    `sh-4.3#`

* via UART:

    `user: root`

    `password: <press enter>`

***

## How to get to a console:
There are three ways to get to the console of Intel Aero Compute Board:
### via HDMI:
**Hardware Prerequisites**:
* USB Hub (Self powered)
* USB 3.0 Micro-B male to USB Type-A female Cable, provided with Intel Aero Compute Board
* HDMI Monitor
* Micro HDMI to HDMI cable
* USB Keyboard
* USB Mouse (optional)

**Procedure**:
* Connect micro HDMI end of cable to the Intel Aero Compute Board and other end of the cable to HDMI monitor
* Connect USB3.0 Micro-B end of the cable to USB 3.0 OTG port of the board. Connect the other end of the cable to the USB hub or USB Keyboard. If you use USB Hub (make sure USB hub is powered), you can connect multiple devices to the Intel Aero board such as USB mouse, USB flash drive, etc
* Connect the wall power adapter to power-on the Intel Aero board. At the GRUB menu, press enter to boot (OS will boot if no response is received within 3 seconds)
* Intel Aero Compute Board will boot to console prompt on the HDMI monitor. If this is first boot, it may take up to 60 seconds.
* Below is the prompt on HDMI:

    `sh-4.3#`

### via ssh:
**Hardware Prerequisite**:
* Micro-B to standard A USB cable.

**Procedure**:
* Connect USB Micro-B end of the cable to USB 3.0 OTG port of the Intel Aero Compute Board. Connect the other end to your Linux host machine
* Connect the wall power adapter to power-on the Intel Aero Compute Board
* Ensure networking is disabled on the host (avoids auto-managing of usb0 interface)
* On Linux host, run below command to assign IP address to usb0 interface:

    ``sudo ifconfig usb0 192.168.7.1``

* Intel Aero IP for usb0 interface is 192.168.7.2. Run below command to ssh into Intel Aero Compute Board from Linux host machine:

    ``ssh root@192.168.7.2``

### via UART(S1):
**Hardware Prerequisite**:
* USB to TTL serial cable

**Procedure**:
* Following is the pin configuration of UART(ttyS1) located on the power connector cable: Black is ground, Blue is RX and Yellow is TX. Connect the USB-TTL serial cable to your host and other end of cable(i.e TTL) to UART breakout with correct mapping of GND,TX and RX.
* Boot to console and edit /etc/inittab file
* Replace line 's0:12345:respawn:/bin/start_getty 115200 ttyS0' with 's1:12345:respawn:/bin/start_getty 115200 ttyS1'
* Save the file and reboot the board
* The console logs will now be routed via UART(ttyS1). Keep in mind, with this change the UART(ttyS1) is being used for console logs and cannot be used to connect or communicate with other external devices such as flight controller etc
* Use [following](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#log-into-intel-aero) credentials to log in onto the UART prompt:

    `root@intel-aero:~#`

***

## Updating the BIOS
BIOS firmware updates for the Intel Aero Compute Board, called “capsules” are distributed as “rpm” packages. The procedure to update the BIOS is given below.

**Prerequisites**:
* The Intel Aero Compute Board should already have a firmware flashed in it
* OS is provisioned and boots to shell

**Flash Capsule**:
* Before you proceed, ensure md5sum of downloaded capsule is same as listed on [Download Center](https://downloadcenter.intel.com/download/26500/UAV-installation-files-for-Intel-Aero-Platform). If md5sum differs, then DO NOT proceed to next step, as it may brick your board. Try downloading the capsule again or contact us to [get help](https://communities.intel.com/community/tech/intel-aero)
* Push the capsule to your system using ssh or a flash drive. When using a flash drive, it is assumed that the it has a known partition file system (i.e. vfat) and that the "rpm" file has been copied into the root folder of the flash drive. The USB flash drive has to be connected to the Intel Aero Compute Board through a hub and pushed in as follows:_

  ```
  root@intel-aero:~# mkdir temp
  root@intel-aero:~# mount -t vfat /dev/sda1 ~/temp
  ```

* Install rpm:

    ```
    root@intel-aero:~# rpm -ivh <capsule-file>
    ```
    Below message indicates rpm being successfully installed in /boot/
    ```
    Preparing...                  ############################################ [100%]
        1. capsule                ############################################ [100%]

    Double check installation by confirming BIOSUPDATE.fv is located in /boot/
    ```

    In case capsule is already installed, it can be removed with below command
    ```
    root@intel-aero:~# rpm -e <capsule_version>
    ```


* Reboot the Intel Aero Compute Board and you should see the BIOS update messages as below on the HDMI screen followed by an automatic reboot with the updated BIOS. 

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

**CAUTION**: 
* **DO NOT** remove power from the Intel Aero Compute Board during capsule update process. The BIOS might get corrupted and the Compute Board may not boot again. [ Read this](https://github.com/intel-aero/meta-intel-aero/wiki/Debug-and-Recovery#below-symptoms-indicate-that-the-platform-is-bricked-in-other-words-does-not-boot) to verify if the board is bricked. In this situation, please contact Intel via [this forum](https://communities.intel.com/community/tech/intel-aero ).

***

## Updating the FPGA Firmware
Follow below instructions to program the on board FPGA

### Connect [Compute Board](https://software.intel.com/en-us/aero/dev-kit) to external flight controller:
    * root@intel-aero:~# cd /etc
    * root@intel-aero:~# jam -aprogram aero_compute_board_only_fpga.jam

### For use with the Intel Aero Ready to Fly Drone ([RTF](https://software.intel.com/en-us/aero/drone-dev-kit)):
    * root@intel-aero:~# cd /etc
    * root@intel-aero:~# jam -aprogram aero_RTF_kit_fpga.jam

***

## Updating the Dronecode PX4 firmware for the Intel Aero Ready To Fly Drone

Follow below instructions to program Dronecode PX4 autopilot firmware for the Intel Aero Ready to Fly Drone

    root@intel-aero:~# cd /etc/px4-fw
    root@intel-aero:~# aerofc_update.sh nuttx-aerofc-v1-default.px4

***

## Yocto Project SDKs Explained
Yocto Project SDKs allows you to develop for a target whose OS image was also built by the Yocto Project. Two types of SDK are available: **standard** and **extensible**. 

**The Standard SDK** provides a cross-development toolchain and libraries tailored to the contents of a specific image. You would use the Standard SDK if you want a traditional cross development toolchain experience.

**The Extensible SDK** (eSDK) has tools that allow you to easily add new applications and libraries to an image, modify the source of an existing component and test changes on the target hardware. The main benefit over the standard SDK is improved team workflow due to web based updates and tighter integration with the OpenEmbedded build system.

We recommend that you use the Extensible SDK. This [wiki page](https://wiki.yoctoproject.org/wiki/Extensible_SDK) has links to documentation on building and using eSDKs.

## Building SDK Installers
SDKs are built using the same bitbake environment that is used to build the OS image. The result is a shell script installer.

For the standard SDK `bitbake intel-aero-image -c populate_sdk` 

or for eSDK `bitbake intel-aero-image -c populate_sdk_ext`

Some images contain tools so that developers can develop "on target". Make sure you use a an image that does not contain such packages or the SDK installer will be unnecessarily large. The SDKs job is to provide a toolchain for cross-development so it will never use one that is part of the image.
### Extensible SDK Configuration
When building an eSDK, you have two main options **full** and **minimal**. Minimal installers are about 35MB and require network connectivity to download components on demand. Full installers are much larger (usually over 1GB and even larger, depending on complexity of the image) but fully self contained. Typically you go for a minimal installer if you are in a position to deliver web based updates. Full details on configuration can be found in this [Yocto Project wiki article](https://wiki.yoctoproject.org/wiki/Developer_Workflow_Improvements#Build_and_Publish_eSDK).


_Prior to developing on Intel-Aero, familarize yourself with yocto [project quick start](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html)_

***

## Develop on Intel Aero
### Getting the BSP source code

Repo is a tool that makes it easier to work with several Git repositories, originally created by and for Android development. It has since been used for other projects. For more information about Repo, see the [Android documentation](https://source.android.com/source/downloading).

To install Repo:

1. Make sure you have a bin/ directory in your home directory and that it is included in your path:
    ```bash
    $ mkdir ~/bin
    $ PATH=~/bin:$PATH
    ```
1. Download the Repo tool and ensure that it is executable:
    ```bash
    $ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo
    ```
Initialize repo and all repositories:

1. Configure git with your real name and email address:
    ```bash
    $ git config --global user.name "Your Name"
    $ git config --global user.email "you@example.com"
    ```

1. Initialize repository with our manifest
    ```bash
    repo init -u https://github.com/intel-aero/intel-aero-manifest.git
    ```

    This will initialize the repositories to the development master branch. You may want to get a previous version instead. For example, to get version v1.3:

    ```bash
    repo init -u https://github.com/intel-aero/intel-aero-manifest.git -m v1.3.xml -b refs/tags/v1.3
    ```

1. Download all repositories
    ```bash
    repo sync
    ```

### Build

In order to build the BSP you will need to initialize your environment:

```bash
cd poky
TEMPLATECONF=meta-intel-aero/conf . oe-init-build-env
```

You will be changed to the build directory. Now type the following command to build the final image:

```bash
bitbake intel-aero-image
```

### Flashing

With the image built, it's time to [flash it.](https://github.com/intel-aero/meta-intel-aero/wiki/02-Initial-Setup#flashing)

_Guideline to contribute to Intel-Aero development_

***

### In order to contribute to Intel-Aero development project:
1. Submit an issue in GitHub for tracking purposes. Ensure to follow the [issue template](https://github.com/intel-aero/meta-intel-aero/issues/1) and submit to correct repository
2. If you have source code changes related to a reported issue, raise a pull request (PR). Please note that review time for a PR is at least a week
3. If the PR looks good, it will be accepted, rebased and merged on top of master branch
4. If the PR does not meet the requirements, the reviewer may ask to address the issues based on the discussion and potentially create a new pull request
5. Once a PR is accepted, a complete validation cycle will be triggered internally
6. Based on the validation report, a PR will be merged. In case of failures, issue will be updated - resetting the process to step 4

***

### Things to remember when submitting a PR:
_Note: All info needed to generate a pull request can be found [Github's Guide](https://guides.github.com/activities/hello-world/#pr)._
* Follow the [Linux Kernel Coding Style](https://www.kernel.org/doc/Documentation/CodingStyle) and [patches guide](https://www.kernel.org/doc/Documentation/SubmittingPatches) when submitting a change. If you are modifying project specific code, please adhere to the project coding style/standard
* The owner of the change needs to have a signed-off-by line at the end of the commit message. This can be done by adding --signoff while committing your changes using git commit command. If more than one developer owns the changes, do indicate so
 * Example: Signed-off-by: Developer Full Name first.last@example.org
 * When creating a commit message, follow below template

    ``````component: short description ``````

    ``````more details paragraph 1  ``````

    ``````more details paragraph 2 ``````

    ``````Signed-off-by: Full Name <first.lastname@example.com> ``````

* Submit test cases and validation reports and logs to the issue reported

***

### LICENSE:
All changes related to kernel must be covered under GPLv2. User mode applications, middle layer or any such changes, should have its own licensing which adheres to open source copyrights. Without proper licensing, a change request cannot be accepted.  Please do not submit any proprietary change request without [proper communication channel](mailto:sys_intel_aero@intel.com) and NDA

If you are adding a new file, it’s imperative that file contains license header and specifies who owns the copyright. Also provide Source code, if you are required by the licensing agreement to provide the original source



_This page contains information debugging and recovery of Intel Aero Compute Board_

***

## Debug

Yocto Kernel can be debugged just like a regular Linux kernel. Some of the tools available are dmesg, devmem2 and ftrace. 

* dmesg - Displays message or driver message. For instance searching for a particular string in the kernel debug output, in this case, the Designware controller driver, can be done as:

    `dmesg | grep dw_dmac`

    Output:

    `dw_dmac INTL9C60:00: Designware DMA Controller, 8 channels`

* devmem2 is a tool to read/write from/to any location in memory, which can be invoked as,
    * devmem2 0x0f140004 h - to read
    * devmem2 0x0f140008 w 0xFFFFFFFF - to write

* Debugging the kernel using Ftrace
    * Follow the link for enabling ftrace ( Referred from [Debugging the kernel using Ftrace](https://lwn.net/Articles/365835/))

* Active debuggers, such as GDB can be used to debug a program on Intel Aero. In order to enable gdb debug, the application has to be compiled with the debug symbols, i.e. to be run on the client (Host machine). “gdb” communication happens over TCP, so an [ssh](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#via-ssh) console over usb0 first needs to be opened. There are 2 parts to enabling gdb debug:

    * gdb server:

    In order to get gdb server running on the Intel-Aero platform, the following change is done in the conf/local.conf     file,

    ```
EXTRA_IMAGE_FEATURES += “tools_debug”
    ```
    With this build, “gdbserver” becomes available on the platform and is started as
    ```
$ gdbserver localhost:2345 /usr/bin/hello
    ```

    * gdb client: 

    Install toolchain for x64 platform, to run the gdb client on the host system. Download the [installer script](http://downloads.yoctoproject.org/releases/yocto/yocto-2.1/toolchain/) and follow the directions to install it. 

    Run the below script to setup the environment:
    ```
$ source /opt/poky/2.1/environment-setup-core2-64-poky-linux
    ```

    Start the client with application binary:
    ```
$ x86_64-poky-linux-gdb <binary>
    ```

    Connect to platform:
    ```
$ target remote 192.168.7.2:2345
    ````

    This will establish gdb debugger connection and commands can be run on the gdb prompt to debug the application. Such as
    ```
(gdb) break main
(gdb) continue
    ```

***

## Recovery

**Below symptoms indicate that the platform is bricked (in other words ‘does not boot’)**:
* If no console logs are observed **and**
* If splash screen for 'Intel Aero Platform for UAVs' is not observed **and**
* If no LEDs are ON **or** the board is stuck with blue LED always ON

***

**How to proceed under above conditions**:
* Reboot several times to confirm above symptoms persists
* Confirm the Power good LED (D48) does not turn ON at all
* [Get help](https://communities.intel.com/community/tech/intel-aero )

***

**How to proceed if OS is corrupted (in other words 'kernel does not fully boot')**:
If the platform displays splash screen, however stuck or hung during the OS boot; sync to stable source code via [git tag](https://github.com/intel-aero/meta-intel-aero/tags) and [build a image](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#build-intel-aero-image). Follow  [prepare a USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#prepare-usb-installer) instructions to [flash the OS again](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#flash-intel-aero-image).

***