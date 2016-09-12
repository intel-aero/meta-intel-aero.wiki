# Debug

Yocto Kernel can be debugged just like a regular Linux kernel. Some of the tools available are dmesg, devmem2 and ftrace. 

* **dmesg **- Displays message or driver message. For instance searching for a particular string in the kernel debug output, in this case, the Designware controller driver, can be done as:

    `dmesg | grep dw_dmac`

    Output:

    `dw_dmac INTL9C60:00: Designware DMA Controller, 8 channels`

* **devmem2 **is a tool to read/write from/to any location in memory, which can be invoked as,
    * devmem2 0x0f140004 h - to read
    * devmem2 0x0f140008 w 0xFFFFFFFF - to write

* Debugging the kernel using **Ftrace**
    * Follow the link for enabling ftrace ( Referred from [Debugging the kernel using Ftrace](https://lwn.net/Articles/365835/))

* **GDB **- GDB or Intel debugger can be used to debug complex programs. The gdbserver has to be started on the target and the client started up on the Host machine as,

    `gdb /path/to/app`

    `(gdb) target remote <target IP>:1234	//To start remote debug session for instance over the network`

    `(gdb) break <Function-to-debug>	//To setup a breakpoint`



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

