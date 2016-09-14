# Debug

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


# Recovery

### Below symptoms indicate that the platform is bricked (in other words ‘does not boot’):
* If no console logs are observed **and**
* If splash screen for 'Intel Aero Platform for UAVs' is not observed **and**
* If no LEDs are ON **or** the board is stuck with blue LED always ON

### How to proceed under above conditions:
* Reboot several times to confirm above symptoms persists
* Confirm the Power good LED (D48) does not turn ON at all
* [Get help](https://communities.intel.com/community/tech/intel-aero )

### How to proceed if OS is corrupted (in other words 'kernel does not fully boot'):
If the platform displays splash screen, however stuck or hung during the OS boot; sync to stable source code via [git tag](https://github.com/intel-aero/meta-intel-aero/tags) and [build a image](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#build-intel-aero-image). Follow by [prepare a USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#prepare-usb-installer) to [flash the OS again](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#flash-intel-aero-image). 


### Pitfalls:

* **DO NOT** remove power adapter from the Intel Aero board during capsule update. If for some reason BIOS is corrupted on Intel Aero board, please contact Intel via [this forum](https://communities.intel.com/community/tech/intel-aero ).

